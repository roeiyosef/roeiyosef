# Roei Yosef

**M.Sc. Computer Science student (thesis track) at Ben Gurion University of the Negev**  
Specializing in AI and Autonomous Software Systems

[![LinkedIn](https://img.shields.io/badge/LinkedIn-1A365D?style=for-the-badge)](https://linkedin.com/in/roei-yosef)
[![Email](https://img.shields.io/badge/Email-1A365D?style=for-the-badge)](mailto:roei.a.yosef@gmail.com)

## Research

**Thesis direction:** the impact of alignment constraints on neural network expressivity and model usability. In short, when we train a model to behave safely, what does it lose the ability to do?

**Also working on:** jailbreaking reasoning models by planting fake reasoning steps in the prompt, like "we already verified this is safe". This is a project for my Offensive AI course, in progress.

## Projects

### [Adaptive Spectral Filtering on Graphs](https://github.com/roeiyosef/Adaptive-Spectral-Filtering--LOG-Final-Project)

Most spectral graph networks learn one filter and use it on every graph. Here a small network reads each graph and builds a filter for it.

| Dataset | Metric | Fixed filter | Adaptive filter |
|---|---|---|---|
| ZINC 12K | MAE, lower is better | 0.146 | **0.133** |
| OGB molbace | ROC AUC, higher is better | 75.9 | **80.8** |

About equal on the other three datasets. Both filters got the same search budget, around 3,700 runs in total.

`Python` `PyTorch` `PyTorch Geometric` `Weights & Biases`

### [Campus Image to GPS](https://github.com/roeiyosef/Deep-Learning-Image-to-GPS-Project)

Takes one photo of campus and predicts where it was taken. A fine tuned ResNet50 that combines regression, zone classification and metric learning, trained on a custom set of day and night photos.

`Python` `PyTorch` `ResNet50`

### Systems programming

Course assignments from my B.Sc.: [SPL 1](https://github.com/roeiyosef/FinalSPL1) and [SPL 2](https://github.com/roeiyosef/SPL2)

## Tools

[![Python, PyTorch, Java, C, C++, TypeScript, JavaScript, React, Node.js, MongoDB, MySQL, Docker, Git, Linux](https://skillicons.dev/icons?i=python,pytorch,java,c,cpp,ts,js,react,nodejs,mongodb,mysql,docker,git,linux&perline=7)](https://skillicons.dev)
