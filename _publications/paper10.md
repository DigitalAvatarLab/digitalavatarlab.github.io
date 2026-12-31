---
caption:
  title: "IntenTalker: Intensity-Aware Speech-Driven Facial Animation"
  subtitle: |
    IEEE Access 2026
  thumbnail: assets/img/publications/2026_ACCESS_th.png


title: |
  IntenTalker: Intensity-Aware Speech-Driven Facial Animation
authors: |
  Jinseon Yang and Sunjin Jung
journal: "IEEE Access, Volume 14, December 2026, Pages 197223-197237"
paper_url: "https://ieeexplore.ieee.org/abstract/document/11841096"

image: assets/img/publications/2026_ACCESS.png

abstract: |
  We present a speech-driven 3D facial animation method that accounts for variations in speech intensity to generate realistic lip motion. Existing approaches have achieved high-fidelity lip synchronization with speech content. However, they largely overlook the physical properties of speech, particularly the influence of vocal effort on lip motion. In real speech, the degree of mouth opening varies significantly depending on context --- such as whispering or shouting --- even for identical utterances. Despite its perceptual importance, this variation has not been explicitly modeled in prior work. To address this limitation, we propose a model that generates realistic lip motion by accounting for speech intensity, enabling the animation to reflect variations in vocal effort. Our system consists of two main components. First, to address the lack of intensity variation in existing datasets, we construct a dataset with controlled intensity levels using a data augmentation pipeline applied to an existing speech-motion dataset. This yields a balanced distribution across multiple loudness levels, providing sufficient data for intensity-aware learning. Second, we develop an intensity-aware deep learning model for speech-driven facial animation that captures both linguistic content and intensity-dependent variations in lip motion. Through quantitative and qualitative evaluations including a user study, we demonstrate that our method more effectively reflects variations in speech intensity than existing speech-driven approaches while maintaining comparable naturalness.
---
