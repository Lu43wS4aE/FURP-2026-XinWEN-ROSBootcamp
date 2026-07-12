# Weekly Progress Log

> Update this file **every week**. Add a new entry at the top for each week.
> This is the first thing we check during review. Keep it honest and specific — it also feeds your attendance record (Rule 1).

**How to use:** copy the *Week template* block below for each new week. Newest week goes at the top.

---

## Week template — copy me

### Week N — YYYY-MM-DD

**Attended this week's meeting:** Yes / No (if No, did you email leave? Yes / No)

**Progress this week**
- _What did you actually do / finish?_

**Challenges & blockers**
- _What got in the way? What are you stuck on?_

**Next steps**
- _What will you do next week?_

**Hours spent (optional):** _e.g. 6h_

**Links (optional):** _commits, notebooks, docs, datasets..._

---

<!-- =================  YOUR ENTRIES BELOW  ================= -->


### Week 1 — 2026-06-15

**Attended this week's meeting:** Yes

**Progress this week**
- Completed the initial sorting of project background and research significance
- Retrieved and read 22 core papers in the research field, and sorted out the development context of mainstream algorithms
- Communicated with the supervisor to confirm the general research direction and phased research nodes
- Built the project document management system and completed the division of the overall research schedule

**Challenges & blockers**
- Some top conference papers cannot be obtained directly through the school database, and full-text resource acquisition is inefficient
- The research scope boundary is not clear enough, and there is a lack of specific quantitative indicators for expected results

**Next steps**
- Apply for library inter-library document delivery permission to supplement missing literature resources
- Sort out the first draft of the literature review, and further narrow the research focus with the supervisor
- Start building the local deep learning experimental environment

**Hours spent (optional):** 8.5h

**Links (optional):** Project launch document, literature note library

---

### Week 2 — 2026-06-22

**Attended this week's meeting:** Yes

**Progress this week**
- Finished the first draft of the literature review, summarized the advantages and limitations of 3 classic baseline models
- Completed the configuration of the local Python experimental environment, and set up the basic code framework of the project
- Screened 5 public datasets in the field, and sorted out the data scale and annotation standards of each dataset
- Submitted the application for the internal dataset of the research group

**Challenges & blockers**
- Public datasets that meet the small-sample scenario are scarce, and the annotation quality of partial data is uneven
- There are version compatibility problems between different dependency packages in environment configuration, which takes extra time to debug

**Next steps**
- Follow up the internal dataset application, and write general data preprocessing scripts at the same time
- Start the reproduction of the U-Net baseline model, and sort out standard experimental evaluation indicators
- Supplement the latest research progress of related directions in the literature review

**Hours spent (optional):** 10h

**Links (optional):** Literature review draft, environment configuration document

---

### Week 3 — 2026-06-29

**Attended this week's meeting:** Yes

**Progress this week**
- Obtained the annotated internal dataset of the research group, and completed data cleaning, format conversion and preprocessing
- Successfully reproduced the U-Net baseline model, completed the first round of training, and obtained basic evaluation indicators including Dice and IoU
- Completed parameter tuning of the baseline model, and optimized training efficiency by adjusting learning rate and batch size
- Sorted out experimental record specifications, and standardized the storage and archiving methods of experimental results

**Challenges & blockers**
- The generalization performance of the baseline model in small-sample scenarios is poor, and the segmentation accuracy of edge regions is significantly lower than expected
- The training data volume is small, and the model is prone to overfitting during the training process

**Next steps**
- Investigate data augmentation strategies suitable for the research scenario, and design a targeted augmentation scheme for small samples
- Try to introduce an attention mechanism module to optimize the encoder part of the baseline model
- Carry out controlled experiments to verify the effect of different optimization strategies

**Hours spent (optional):** 12h

**Links (optional):** Baseline model code repository, first-round experiment result record

---

### Week 4 — 2026-07-06

**Attended this week's meeting:** Yes

**Progress this week**
- Completed the development and testing of the scenario-specific data augmentation module, which enriched the diversity of training samples
- Added the attention mechanism module to the baseline model, and the optimized model's IoU index increased by 4.2% compared with the baseline
- Completed 3 groups of controlled experiments, sorted out and visualized the comparative results of each group
- Started to sort out phased research results and prepared the outline of the mid-term report

**Challenges & blockers**
- The variable control of ablation experiments is not precise enough, and the result fluctuation of repeated experiments is large
- The optimization effect of the model on small target regions is still limited, and there is a gap with the expected goal

**Next steps**
- Fix the random seed of all experiments, complete multi-round repeated experiments, and eliminate result interference caused by random factors
- Optimize the loss function, try to introduce weights for small target regions to improve segmentation performance
- Improve the content of the mid-term report and prepare for the mid-term project defense

**Hours spent (optional):** 11.5h

**Links (optional):** Optimized model commit record, phased experiment report


