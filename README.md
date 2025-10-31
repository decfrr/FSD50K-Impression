# Important Notice
Please note that the dataset will be made available soon.

# FSD50K-Impressions
This repository contains a dataset of **4,110 environmental sounds**, annotated across **five key perceptual dimensions** using the **semantic differential (SD) method**.

The dataset was constructed by extending a subset of **FSD50K**, providing human impression ratings that enable multidimensional perceptual analysis and modeling.


## Citation
```
@inproceedings{Nishijima2025,
    author = "Nishijima, Hiroshi and Saito, Daisuke and Minematsu, Nobuaki",
    title = "A Revisit of Audio Evaluation through Human Impressions: Defining and Modeling a Multidimensional Perceptual Task",
    booktitle = "Proceedings of the 10th Workshop on Detection and Classification of Acoustic Scenes and Events (DCASE 2025)",
    address = "Barcelona, Spain",
    month = "October",
    year = "2025",
    pages = "145--149",
    abstract = "Current audio evaluation paradigms predominantly rely on technical metrics or single-dimensional subjective scores. These methods inadequately capture the multifaceted nature of human auditory perception. This paper reframes audio evaluation as a multidimensional perceptual task. We formally define subjective impression as a computational problem with measurable dimensions. To this end, we introduce a new dataset of 4,110 environmental sounds from FSD50K. It is annotated with five perceptual dimensions: pleasantness, clarity, brightness, calmness, and immersion. Our analysis reveals both independence and meaningful correlations within this perceptual space. A notable finding is the strong relationship between pleasantness and calmness. Furthermore, we demonstrate the feasibility of automated impression prediction. Our baseline models use fine-tuned BEATs representations and achieve a mean squared error below 0.7. This value corresponds to an average deviation of less than one point on a seven-point scale. This work provides the foundation for a human-centered evaluation of audio generation systems and sound design. It enables assessment based on nuanced perceptual qualities rather than technical fidelity alone.",
    isbn = "978-84-09-77652-8",
    doi = "10.5281/zenodo.17251589"
}
```
