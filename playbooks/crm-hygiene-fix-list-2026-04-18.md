# CRM Hygiene Fix List

Date: 2026-04-18  
Purpose: remove name collisions and ambiguous deal naming in the live HubSpot pipeline so Colin and Alex stop missing or confusing active opportunities.

## Naming standard to adopt
Use this format for all new and existing Track A deals:

**[First Name] [Last Name] - [Offer / Motion] - [Descriptor]**

Examples:
- Sam George - Fractional Advisory Sprint - Transitioning Executive
- Chris Thomas - Series-A Engagement - Board Advisor
- Amit Gupta - Series-A Engagement - AI / Life Sciences
- Amit Ramakrishnan - Series-A Engagement - £9.3k

This does three things:
1. preserves the human name
2. makes the commercial motion obvious
3. adds one instant differentiator

---

## Immediate fixes needed

### 1. Amit collision, live issue
**Problem:** two active Amit deals, same pipeline, same stage  
**Risk:** very high, already causing operational misses

#### Current records
- Amit Ramakrishnan - Series-A Engagement
- Amit Gupta - Series-A Engagement

#### Recommended rename
- **Amit Ramakrishnan - Series-A Engagement - £9.3k**
- **Amit Gupta - Series-A Engagement - AI / Life Sciences**

#### Why
Both are currently BANT Qualified. The extra descriptor makes them instantly distinguishable in list views, tasks, and search.

---

### 2. Robert collision, active but lower risk
**Problem:** two Roberts in the open pipeline  
**Risk:** medium

#### Current records
- Robert Turner - Series-A Engagement
- Robert Petrausch - Series-A Engagement

#### Recommended rename
- **Robert Turner - Series-A Engagement - Nurture**
- **Robert Petrausch - Series-A Engagement - BANT Qualified**

#### Why
Their stages already differ materially. The label makes the distinction obvious at a glance.

---

### 3. Milan Shah / 444Dental duplication pattern
**Problem:** same contact tied to two ambiguous deals  
**Risk:** high, because names are not person-led and one is extremely vague

#### Current records
- 444Dental
- CTO/CRO

#### Recommended rename
- **Milan Shah - 444Dental - Verbal Approval**
- **Milan Shah - CTO/CRO - Verbal Approval**

#### Why
Right now these are nearly impossible to interpret quickly. They should be person-linked and commercially legible.

---

### 4. Generic deal name with missing surname
**Problem:** incomplete deal naming  
**Risk:** medium

#### Current record
- John - AI Governance

#### Recommended action
- Find the associated contact and rename to full format, for example:  
  **John [Surname] - AI Governance - [Stage / Motion]**

#### Why
Single-name deals are weak records and become impossible to search cleanly later.

---

### 5. Inconsistent prefixing
**Problem:** mixed naming styles across otherwise similar Track A deals  
**Examples:**
- Series-A Fractional - Andy Barbeau
- Series-A Cloud: Kurt Cannon
- Liza Heid - Fractional Cloud
- Sam George - Fractional Advisory Onboarding
- Chris Thomas - Series-A Engagement

#### Recommendation
Normalise around one naming family for Track A.

Preferred format:
- **[Name] - Series-A Engagement - [Descriptor]**

If offer-specific detail matters:
- **[Name] - Fractional Advisory Sprint - [Descriptor]**

#### Why
Right now the pipeline mixes brand names, product names, and engagement types. That makes sorting and pattern recognition harder than it needs to be.

---

## Best operational fix beyond renaming
Create one internal property:

### `deal_short_label`
**Type:** single-line text

Examples:
- Amit G - AI / Life Sciences
- Amit R - £9.3k
- Robert P - BANT
- Robert T - Nurture

This gives you a fast internal shorthand for views and tasks without overloading the main deal name.

---

## Process rule for all new deals
Before a deal is created or renamed, check that the name includes:
1. full first and last name
2. clear commercial motion or offer
3. one distinguishing descriptor if the name could collide

If any of those are missing, the record is not clean enough.

---

## Priority order

### Fix now
1. Amit Ramakrishnan / Amit Gupta
2. Milan Shah / 444Dental / CTO/CRO
3. John - AI Governance

### Fix next
4. Robert Turner / Robert Petrausch
5. standardise inconsistent Track A naming

---

## Recommendation
This is worth doing properly because pipeline hygiene is not cosmetic. It directly affects follow-up quality, scoring accuracy, and whether Colin spends time on the right deal.
