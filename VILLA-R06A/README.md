# Villa – Update R06 Rev.A (revised per consultant comments)

**Source:** `VILLA-UPD-R06` (P6 XML, DD 28-Oct-26) and the consultant review of the schedule submitted 01-Nov-26 (13 comments + note)
**Output:** `VILLA-UPD-R06A.xml` (Project ID `VILLA-UPD-R06A`, so importing it does not overwrite R06)
**Data date:** unchanged, 28-Oct-26. This is a resubmission of R06; progress after 28-Oct is not included.
**Scheduling:** Retained Logic, calendar *KSA 6-Day 8h + Recorded Working Fridays* (as in R06)

> Before any change was made, the CPM engine used here reproduced every R06 date and Total Float exactly as the P6 printout shows (handover TF −24, MS-0010 TF 74, …). A round-trip check on the written R06A file gives 0 mismatches.

## Files
| File | Content |
|---|---|
| `VILLA-UPD-R06A.xml` | P6 XML ready to import: 142 activities (128 + 14 new), 230 relationships |
| `VILLA-R06A_Comment-Response-Sheet.xlsx` | **Comment Response Sheet**, key milestones R06 vs R06A, full change log, activity comparison, assumptions to verify |

## Result
| Milestone | R06 | R06A | Shift |
|---|---|---|---|
| MS-0005 Engineering & Shop Drawings Approved | 07-Oct-26 A | 17-Nov-26 | +41 cd |
| MS-0010 Foundations Complete | 02-Nov-26 | 14-Nov-26 | +12 cd |
| MS-0025 Pool, Tanks & Site Works Complete | 17-Nov-26 | 01-Dec-26 | +14 cd |
| MS-0020 Structural Concrete Complete | 31-Jan-27 | 21-Feb-27 | +21 cd |
| MS-0030 Masonry Works Complete | 20-Feb-27 | 31-Mar-27 | +39 cd |
| **MS-0040 Substantial Completion** | **24-Feb-27 (TF −24)** | **31-Mar-27 (TF −54)** | **+35 cd** |

**New critical path:** column shop drawings E-1200 → E-1210 → E-1220 → remaining GF columns V-4000 → GF columns pour → GF slab → 1F columns & slab → roof columns & slab → C-6075 → roof blockwork V-7020 → external plaster V-7035 → V-7030 → MS-0030 → MS-0040.

**Where the extra 30 days come from:**
1. Column shop drawings reverted to Not Started (comment 3). GF columns cannot be completed and poured before 16/17-Nov, roughly 3 weeks later than R06.
2. Plaster added (comment 13). External plaster after roof blockwork and parapet adds about 2.5 weeks at the end of the path.

## Assumptions to confirm
Listed in the *Assumptions to Verify* sheet. The main ones:
- **Comment 8:** tank walls cast monolithically with the cover slab on 28-Sep.
- **Comment 10:** Zone B rebar 16–19 Sep, inspection 20-Sep.
- **Comment 4:** tank backfill not yet done.
- **Comment 9:** E-1530 is also outstanding.
- **Comment 13:** plaster durations.
- **Note:** lift shaft walls are RC.

## Import in P6
1. File → Import → XML → `VILLA-UPD-R06A.xml` → **Create New Project**.
2. Assign the same baseline as R06, then F9 at DD 28-Oct-26 with Retained Logic.
