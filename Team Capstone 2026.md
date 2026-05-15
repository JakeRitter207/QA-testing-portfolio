## 

| Test Case(TC) ID:  TC 00  |  |  | Feature Area: Current Test Feature |  |
| :---: | ----- | ----- | ----- | :---: |
| **Test Steps** |  |  | **Preconditions** | **Expected Results** |
|  |  |  | Needed Conditions for test. |  |
| **Results Actual** |  |  | **Additional Notes** | **Complete Date: (  )** |  
|  |  |  |  |  |  
<br>

| Test Case(TC) ID:  TC 02  |  |  | Feature Area: Create Multiple Events |  |
| :---: | ----- | ----- | ----- | :---: |
| **Test Steps** |  |  | **Preconditions** | **Expected Results** |
| Create 3 valid events with different dates |  |  | None | All 3 appear in list; counts and fields match inputs  |
| **Results Actual** |  |  | **Additional Notes** | **Complete Date: (  )** |
|  |  |  |  |  |  
<br>

| Test Case(TC) ID:  TC 03  |  |  | Feature Area: View Event Details |  |
| :---: | ----- | ----- | ----- | :---: |
| **Test Steps** |  |  | **Preconditions** | **Expected Results** |
| Select event in list (or open details screen) |  |  | At least 1 saved event | Selected event data displays correctly |
| **Results Actual** |  |  | **Additional Notes** | **Complete Date: (  )** |
|  |  |  |  |  |
<br>

| Test Case(TC) ID:  TC 04  |  |  | Feature Area: Edit Event Save |  |
| :---: | ----- | ----- | ----- | :---: |
| **Test Steps** |  |  | **Preconditions** | **Expected Results** |
| Select event & click edit Change the following information***NameTypeContact*** Save |  |  | At least 1 saved event  | List updates; persisted record reflects edits  |
| **Results Actual** |  |  | **Additional Notes** | **Complete Date: (  )** |
|  |  |  |  |  |
<br>

| Test Case(TC) ID:  TC 05  |  |  | Feature Area: Delete Event |  |
| :---: | ----- | ----- | ----- | :---: |
| **Test Steps** |  |  | **Preconditions** | **Expected Results** |
| Select event and click delete & confirm |  |  | At least 2 saved events | Event removed from list; remaining events unchanged |
| **Results Actual** |  |  | **Additional Notes** | **Complete Date: (  )** |
|  |  |  |  |  |
<br>

| Test Case(TC) ID:  TC 06  |  |  | Feature Area: Name Required |  |
| :---: | ----- | ----- | ----- | :---: |
| **Test Steps** |  |  | **Preconditions** | **Expected Results** |
| Leave Name blank and fill out other required fields |  |  | Add Event form open | Submission blocked; error message shown for Name |
| **Results Actual** |  |  | **Additional Notes** | **Complete Date: (  )** |
|  |  |  |  |  |
<br>

| Test Case(TC) ID:  TC 07  |  |  | Feature Area: Contact Required |  |
| :---: | ----- | ----- | ----- | :---: |
| **Test Steps** |  |  | **Preconditions** | **Expected Results** |
| Leave Contact blank & click Submit |  |  | Add Event form open | Submission blocked; contact error shown  |
| **Results Actual** |  |  | **Additional Notes** | **Complete Date: (  )** |
|  |  |  |  |  |
<br>

| Test Case(TC) ID:  TC 08  |  |  | Feature Area: Date Required |  |
| :---: | ----- | ----- | ----- | :---: |
| **Test Steps** |  |  | **Preconditions** | **Expected Results** |
| Do not select a date (or clear date if allowed) |  |  | Add Event form open. | Submission blocked; date error shown  |
| **Results Actual** |  |  | **Additional Notes** | **Complete Date: (  )** |
|  |  |  |   |  |
<br>

| Test Case(TC) ID:  TC 09  |  |  | Feature Area: Type Required |  |
| :---: | ----- | ----- | ----- | :---: |
| **Test Steps** |  |  | **Preconditions** | **Expected Results** |
| Leave Type unset (or default invalid option) |  |  | Add Event form open | Submission blocked; type error shown |
| **Results Actual** |  |  | **Additional Notes** | **Complete Date: (  )** |
|  |  |  |   |  |
<br>

| Test Case(TC) ID:  TC 10  |  |  | Feature Area: Phone Format Invalid |  |
| :---: | ----- | ----- | ----- | :---: |
| **Test Steps** |  |  | **Preconditions** | **Expected Results** |
| Enter invalid phone (letters, too short) and submit |  |  | Add Event form open | Submission blocked OR message prompts correction (based on rule) |
| **Results Actual** |  |  | **Additional Notes** | **Complete Date: (  )** |
|  |  |  |   |  |
<br>

| Test Case(TC) ID:  TC 11  |  |  | Feature Area: Email Format Invalid |  |
| :---: | ----- | ----- | ----- | :---: |
| **Test Steps** |  |  | **Preconditions** | **Expected Results** |
| Enter invalid email (missing @ or domain) and submit |  |  | Add Event form open | Submission blocked OR message prompts correction (based on rule) |
| **Results Actual** |  |  | **Additional Notes** | **Complete Date: (  )** |
|  |  |  |   |  |
<br>

| Test Case(TC) ID:  TC 12  |  |  | Feature Area: “Other” Requires Details |  |
| :---: | ----- | ----- | ----- | :---: |
| **Test Steps** |  |  | **Preconditions** | **Expected Results** |
| Choose Type \= Other; leave Details empty & submit |  |  | Add Event form open | Submission blocked; details required when “Other” is selected |
| **Results Actual** |  |  | **Additional Notes** | **Complete Date: (  )** |
|  |  |  |   |  |
<br>

| Test Case(TC) ID:  TC 13  |  |  | Feature Area: Details MIssing Warning |  |
| :---: | ----- | ----- | ----- | :---: |
| **Test Steps** |  |  | **Preconditions** | **Expected Results** |
| Leave Details empty (when not required) & submit |  |  | Add Event form open | Warning prompt appears; Yes continues, No returns to form |
| **Results Actual** |  |  | **Additional Notes** | **Complete Date: (  )** |
|  |  |  |   |  |
<br>

| Test Case(TC) ID:  TC 14  |  |  | Feature Area: Duplicate Date Block |  |
| :---: | ----- | ----- | ----- | :---: |
| **Test Steps** |  |  | **Preconditions** | **Expected Results** |
| Attempt to create a new event with Date A & submit |  |  | At least 1 saved event on Date A | Submission blocked; conflict message shown; event not saved |
| **Results Actual** |  |  | **Additional Notes** | **Complete Date: (  )** |
|  |  |  |   |  |
<br>

| Test Case(TC) ID:  TC 15  |  |  | Feature Area: Non-Conflicting Date Pass |  |
| :---: | ----- | ----- | ----- | :---: |
| **Test Steps** |  |  | **Preconditions** | **Expected Results** |
| Create event on a different date |  |  | At least 1 saved event. | Event saves successfully; appears in list |
| **Results Actual** |  |  | **Additional Notes** | **Complete Date: (  )** |
|  |  |  |   |  |
<br>

| Test Case(TC) ID:  TC 16  |  |  | Feature Area: Cancel New Event |  |
| :---: | ----- | ----- | ----- | :---: |
| **Test Steps** |  |  | **Preconditions** | **Expected Results** |
| Enter Valid data & click Cancel |  |  | Add Event form opens | Returns to list; no event added; no data persisted |
| **Results Actual** |  |  | **Additional Notes** | **Complete Date: (  )** |
|  |  |  |   |  |
<br>

| Test Case(TC) ID:  TC 17  |  |  | Feature Area: Edit Then Cancel Without Changes |  |
| :---: | ----- | ----- | ----- | :---: |
| **Test Steps** |  |  | **Preconditions** | **Expected Results** |
| Edit event & cancel |  |  | At least 1 saved event | Original unchanged, list unchanged |
| **Results Actual** |  |  | **Additional Notes** | **Complete Date: (  )** |
|  |  |  |   |  |
<br>

| Test Case(TC) ID:  TC 18 |  |  | Feature Area: Edit Then Cancel With Changes  |  |
| :---: | ----- | ----- | ----- | :---: |
| **Test Steps** |  |  | **Preconditions** | **Expected Results** |
| Edit event, change fields & cancel |  |  | At least 1 saved event | Original unchanged, changes discarded |
| **Results Actual** |  |  | **Additional Notes** | **Complete Date: (  )** |
|  |  |  |   |  |
<br>

| Test Case(TC) ID:  TC 19  |  |  | Feature Area: Edit Then Save With Changes |  |
| :---: | ----- | ----- | ----- | :---: |
| **Test Steps** |  |  | **Preconditions** | **Expected Results** |
| Edit event, change fields & save |  |  | At least 1 saved event | Original updated; list updated; persists |
| **Results Actual** |  |  | **Additional Notes** | **Complete Date: (  )** |
|  |  |  |   |  |
<br>

| Test Case(TC) ID:  TC 20  |  |  | Feature Area: Persistence After Restart |  |
| :---: | ----- | ----- | ----- | :---: |
| **Test Steps** |  |  | **Preconditions** | **Expected Results** |
| Close app completely & reopen app |  |  | At least 2 saved events | Saved events reload; list matches pre-close state |
| **Results Actual** |  |  | **Additional Notes** | **Complete Date: (  )** |
|  |  |  |   |  |
<br>

| Test Case(TC) ID:  TC 21  |  |  | Feature Area: Persistence After Edit |  |
| :---: | ----- | ----- | ----- | :---: |
| **Test Steps** |  |  | **Preconditions** | **Expected Results** |
| Edit event, save, close & reopen |  |  | At least 1 saved event | Edited value remain after reload |
| **Results Actual** |  |  | **Additional Notes** | **Complete Date: (  )** |
|  |  |  |   |  |
<br>

| Test Case(TC) ID:  TC 22  |  |  | Feature Area: Persistence After Delete |  |
| :---: | ----- | ----- | ----- | :---: |
| **Test Steps** |  |  | **Preconditions** | **Expected Results** |
| Delete an event, close app, reopen |  |  | At least 2 saved events | Deleted event remains removed; no reappearing records |
| **Results Actual** |  |  | **Additional Notes** | **Complete Date: (  )** |
|  |  |  |   |  |
<br>


