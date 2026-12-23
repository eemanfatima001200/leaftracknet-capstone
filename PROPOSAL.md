**Capstone Proposal (Track A: Research)**

**Student:** Eeman \| **Roll number:** 582125

**Project:** Reproducing and extending LeafTrackNet for leaf tracking
in top-down plant phenotyping **Repository:**
github.com/eemanfatima001200/leaftracknet-capstone

**1. Benchmark paper**

- **Citation:** S. Liu, M. Babor, C. Verduyn, B. Vandenberghe, B.
Betoni Parodi, C. Weltzien, M. M.-C. Höhne, “LeafTrackNet: A deep
learning framework for robust leaf tracking in top-down plant
phenotyping,” Computers and Electronics in Agriculture, vol. 256, p.
112417, 2027. DOI: 10.1016/j.compag.2026.112417

- **Link:** sciencedirect.com/science/article/pii/S016816992601015X
(paper PDF attached)

- **Venue and rank:** Computers and Electronics in Agriculture, a
peer-reviewed journal (published 2026). Scimago quartile: Q1.

- **Code and data (public):** code at
github.com/shl-shawn/LeafTrackNet; CanolaTrack dataset, YOLOv10
proposals and trained weights at
huggingface.co/datasets/shl-shawn/CanolaTrack

**2. Result to reproduce**

Table 3 of the paper, the LeafTrackNet row on the CanolaTrack test set
(37 plants, 1147 images). Main metric: **HOTA = 88.03**. I will also
compare DetA (92.25), AssA (84.07), MOTA (93.64) and IDF1 (92.90),
reported by the authors as the mean of three runs.

**3. Research question**

**Does adding Gaussian noise to the CanolaTrack test images lower the
HOTA of 88.03 reported in Table 3, and by how much?**

Secondary question: how sensitive is HOTA to the age threshold
(tau<sub>a</sub>)? The paper only compares tau<sub>a</sub> = 0 and 5
and says a broader evaluation is needed.

**4. Data and compute**

- **Data:** CanolaTrack (5704 RGB images of 184 canola plants over 31
days, 31,840 annotated leaves) and the authors’ YOLOv10 detection
proposals.

- **Compute:** Google Colab (free T4 GPU). The authors used four V100S
GPUs, so I will use their released proposals and weights for the
official baseline and train my own MobileNetV3 embedding network on a
subset of the training plants. • **Tools:** PyTorch, SciPy (Hungarian
matching) and the official TrackEval tool to compute HOTA.

**5. Plan**

- **By 4 December:** run the released weights on the test set and
evaluate with TrackEval (baseline numbers); implement the tracker
myself (cosine similarity, Hungarian assignment, memory bank with EMA
update and age counter); push code and first results to the
repository.

- **By 18 December:** train my own embedding network (triplet loss)
and compare with the paper’s number; run the noise and age-threshold
experiments with a results table and plots; write the 4 to 6 page IEEE
paper with at least 8 real references.

- **Fallback:** if training my own embedding network is too slow on
Colab, I will use the released weights only and run the noise and
age-threshold experiments on a subset of the test plants, and explain
the difference from the paper.
