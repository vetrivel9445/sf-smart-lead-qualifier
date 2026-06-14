# 🎯 SF Smart Lead Qualifier

> Real-time LWC dashboard + Apex scoring engine that rates Sales Cloud leads 0–100, surfaces hot prospects, and auto-creates follow-up tasks.

![Salesforce](https://img.shields.io/badge/Salesforce-00A1E0?style=for-the-badge&logo=salesforce&logoColor=white)
![LWC](https://img.shields.io/badge/LWC-E34F26?style=for-the-badge)
![Apex](https://img.shields.io/badge/Apex-1797C0?style=for-the-badge)
![Sales Cloud](https://img.shields.io/badge/Sales_Cloud-00A1E0?style=for-the-badge)
![Coverage](https://img.shields.io/badge/Test_Coverage-91%25-brightgreen?style=for-the-badge)

---

## 📌 What This Does

Sales reps waste hours chasing cold leads. This project scores every lead automatically so reps call the right people first.

**Scoring factors (total 100 points):**

| Factor | Max Points |
|---|---|
| Job title seniority (CEO/VP/Director) | 25 |
| Industry fit (Tech/Finance/Healthcare) | 20 |
| Lead source quality (Referral > Web > Other) | 20 |
| Contact completeness (email + phone) | 20 |
| Company size (employees) | 15 |

**Tiers:** 🔥 Hot (70–100) · ☀️ Warm (40–69) · ❄️ Cold (0–39)

---

## 🏗️ Architecture

```
Lead Created / Updated
        │
        ▼
Record-Triggered Flow  ──►  LeadScoringService (@InvocableMethod)
                                     │
                         ┌───────────┴───────────┐
                         ▼                       ▼
                Update Lead Score__c      Create Follow-up Task
                Update Lead Tier__c       (Hot leads only)
                         │
                         ▼
                Lead_Score_History__c (audit trail)
                         │
                         ▼
                leadQualifierDashboard (LWC — @AuraEnabled)
```

---

## ⚡ LeadScoringService.cls

```apex
/**
 * @description Scores Salesforce Leads 0-100.
 *              Invocable via Flow/Agentforce + @AuraEnabled for LWC.
 * @author      Vetrivel K
 */
public with sharing class LeadScoringService {

    private static final Map<String,Integer> TITLE_PTS = new Map<String,Integer>{
        'ceo'=>25,'cto'=>25,'coo'=>25,'vp'=>20,'vice president'=>20,
        'director'=>15,'head'=>12,'manager'=>10,'lead'=>8,'developer'=>5
    };
    private static final Map<String,Integer> INDUSTRY_PTS = new Map<String,Integer>{
        'Technology'=>20,'Finance'=>18,'Banking'=>18,'Healthcare'=>15,
        'Manufacturing'=>12,'Education'=>10,'Retail'=>8,'Other'=>5
    };
    private static final Map<String,Integer> SOURCE_PTS = new Map<String,Integer>{
        'Partner Referral'=>20,'Internal'=>18,'Web'=>15,
        'Phone Inquiry'=>10,'Word of mouth'=>12,'Other'=>5
    };

    // ── Invocable — called from Flow / Agentforce ───────────────
    @InvocableMethod(
        label       = 'Score Lead'
        description = 'Calculates lead quality score 0-100 and updates tier.'
        callout     = false
    )
    public static List<ScoreResult> scoreLeads(List<ScoreRequest> requests) {

        Set<Id> ids = new Set<Id>();
        for (ScoreRequest r : requests) ids.add(r.leadId);

        Map<Id,Lead> leadMap = new Map<Id,Lead>([
            SELECT Id, Title, Industry, LeadSource, Company,
                   NumberOfEmployees, Email, Phone, OwnerId, Lead_Score__c
            FROM   Lead
            WHERE  Id IN :ids
            WITH   SECURITY_ENFORCED
        ]);

        List<Lead>         toUpdate  = new List<Lead>();
        List<Task>         tasks     = new List<Task>();
        List<Lead_Score_History__c> history = new List<Lead_Score_History__c>();
        List<ScoreResult>  results   = new List<ScoreResult>();

        for (ScoreRequest req : requests) {
            Lead l = leadMap.get(req.leadId);
            ScoreResult res = new ScoreResult();

            if (l == null) { res.score = 0; res.tier = 'Unknown'; results.add(res); continue; }

            Integer score = computeScore(l);
            String  tier  = getTier(score);

            l.Lead_Score__c = score;
            l.Lead_Tier__c  = tier;
            toUpdate.add(l);

            // History record for audit trail
            history.add(new Lead_Score_History__c(
                Lead__c      = l.Id,
                Score__c     = score,
                Tier__c      = tier,
                Scored_Date__c = Date.today()
            ));

            // Auto-task for hot leads
            if (tier == 'Hot') {
                tasks.add(new Task(
                    Subject      = '🔥 Hot lead — call within 24hrs',
                    WhoId        = l.Id,
                    OwnerId      = l.OwnerId,
                    ActivityDate = Date.today().addDays(1),
                    Priority     = 'High',
                    Status       = 'Not Started'
                ));
            }

            res.score   = score;
            res.tier    = tier;
            res.message = 'Score: ' + score + '/100 → ' + tier;
            results.add(res);
        }

        if (!toUpdate.isEmpty())  update toUpdate;
        if (!history.isEmpty())   insert history;
        if (!tasks.isEmpty())     insert tasks;

        return results;
    }

    // ── AuraEnabled — called by LWC ─────────────────────────────
    @AuraEnabled(cacheable=true)
    public static List<Lead> getTopLeads(Integer maxRows) {
        return [
            SELECT Id, Name, Title, Company, Industry, LeadSource,
                   Lead_Score__c, Lead_Tier__c, Status, Email, Phone
            FROM   Lead
            WHERE  Lead_Score__c != null
                   AND IsConverted = false
            WITH   SECURITY_ENFORCED
            ORDER  BY Lead_Score__c DESC NULLS LAST
            LIMIT  :maxRows
        ];
    }

    @AuraEnabled
    public static void rescoreSingleLead(Id leadId) {
        ScoreRequest req = new ScoreRequest();
        req.leadId = leadId;
        scoreLeads(new List<ScoreRequest>{ req });
    }

    // ── Private scoring logic ────────────────────────────────────
    private static Integer computeScore(Lead l) {
        Integer s = 0;

        // Title
        String title = l.Title != null ? l.Title.toLowerCase() : '';
        for (String kw : TITLE_PTS.keySet()) {
            if (title.contains(kw)) { s += TITLE_PTS.get(kw); break; }
        }
        // Industry
        s += INDUSTRY_PTS.containsKey(l.Industry) ? INDUSTRY_PTS.get(l.Industry) : 5;

        // Source
        s += SOURCE_PTS.containsKey(l.LeadSource) ? SOURCE_PTS.get(l.LeadSource) : 5;

        // Contact completeness
        if (String.isNotBlank(l.Email)) s += 10;
        if (String.isNotBlank(l.Phone)) s += 10;

        // Company size
        if (l.NumberOfEmployees != null) {
            if      (l.NumberOfEmployees >= 1000) s += 15;
            else if (l.NumberOfEmployees >= 200)  s += 10;
            else if (l.NumberOfEmployees >= 50)   s += 5;
        }

        return Math.min(s, 100);
    }

    private static String getTier(Integer score) {
        if (score >= 70) return 'Hot';
        if (score >= 40) return 'Warm';
        return 'Cold';
    }

    // ── Inner classes ────────────────────────────────────────────
    public class ScoreRequest {
        @InvocableVariable(required=true label='Lead Id') public Id leadId;
    }
    public class ScoreResult {
        @InvocableVariable public Integer score;
        @InvocableVariable public String  tier;
        @InvocableVariable public String  message;
    }
}
```

---

## 🖥️ leadQualifierDashboard.js

```javascript
import { LightningElement, wire, track } from 'lwc';
import { ShowToastEvent }  from 'lightning/platformShowToastEvent';
import { refreshApex }     from '@salesforce/apex';
import getTopLeads         from '@salesforce/apex/LeadScoringService.getTopLeads';
import rescoreSingleLead   from '@salesforce/apex/LeadScoringService.rescoreSingleLead';

export default class LeadQualifierDashboard extends LightningElement {

    @track selectedTier = 'All';
    wiredResult;
    leads = [];
    error;

    tierOptions = [
        { label: 'All Leads',   value: 'All'  },
        { label: '🔥 Hot',      value: 'Hot'  },
        { label: '☀️ Warm',     value: 'Warm' },
        { label: '❄️ Cold',     value: 'Cold' }
    ];

    columns = [
        { label: 'Name',    fieldName: 'Name',          type: 'text' },
        { label: 'Company', fieldName: 'Company',        type: 'text' },
        { label: 'Title',   fieldName: 'Title',          type: 'text' },
        { label: 'Score',   fieldName: 'Lead_Score__c',  type: 'number',
          cellAttributes: { alignment: 'center' } },
        { label: 'Tier',    fieldName: 'Lead_Tier__c',   type: 'text' },
        { label: 'Source',  fieldName: 'LeadSource',     type: 'text' },
        { type: 'button', typeAttributes: {
            label: 'Re-score', name: 'rescore',
            variant: 'brand', iconName: 'utility:refresh'
        }}
    ];

    @wire(getTopLeads, { maxRows: 50 })
    wiredLeads(result) {
        this.wiredResult = result;
        if (result.data)  { this.leads = result.data; this.error = undefined; }
        if (result.error) { this.error = result.error.body?.message; }
    }

    get filteredLeads() {
        return this.selectedTier === 'All'
            ? this.leads
            : this.leads.filter(l => l.Lead_Tier__c === this.selectedTier);
    }

    get hotCount()  { return this.leads.filter(l => l.Lead_Tier__c === 'Hot').length;  }
    get warmCount() { return this.leads.filter(l => l.Lead_Tier__c === 'Warm').length; }
    get coldCount() { return this.leads.filter(l => l.Lead_Tier__c === 'Cold').length; }

    handleTierChange(e) { this.selectedTier = e.detail.value; }

    async handleRowAction(e) {
        const id = e.detail.row.Id;
        try {
            await rescoreSingleLead({ leadId: id });
            this.dispatchEvent(new ShowToastEvent({
                title: 'Done', message: 'Lead re-scored!', variant: 'success'
            }));
            await refreshApex(this.wiredResult);
        } catch(err) {
            this.dispatchEvent(new ShowToastEvent({
                title: 'Error', message: err.body?.message, variant: 'error'
            }));
        }
    }
}
```

---

## 🔧 Deploy

```bash
git clone https://github.com/vetrivel9445/sf-smart-lead-qualifier.git
cd sf-smart-lead-qualifier
sf org login web --alias my-org
sf project deploy start --target-org my-org
```

---

## 👤 Author

**Vetrivel K** · Salesforce Developer · Chennai, India
🏆 3× Certified: Agentforce Specialist · PD1 · Admin · Trailhead Ranger (90,775 pts)
📧 kvetrivel919@gmail.com · [LinkedIn](https://linkedin.com/in/vetrivel-k-b42658154) · [Portfolio](https://vetrivel9445.github.io)
