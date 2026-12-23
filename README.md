<img src="header.svg" alt="Roei Yosef, M.Sc. Computer Science, Ben Gurion University of the Negev" width="100%">

I specialize in AI and Autonomous Software Systems. I build models, try to break them, and measure what actually works.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-1A365D?style=for-the-badge)](https://linkedin.com/in/roei-yosef)

## Research

**Thesis direction:** the impact of alignment constraints on neural network expressivity and model usability. In short, when we train a model to behave safely, what does it lose the ability to do?

**In progress:** jailbreaking reasoning models by planting fake reasoning steps in the prompt, like "we already verified this is safe". A project for my Offensive AI course.

## Projects

<table>
<tr>
<td width="50%" valign="top">

### [Adaptive Spectral Filtering on Graphs](https://github.com/roeiyosef/Adaptive-Spectral-Filtering--LOG-Final-Project)

Most spectral graph networks learn one filter and use it on every graph. Here a small network reads each graph and builds a filter for it.

**ZINC** error: 0.146 → **0.133**<br>
**OGB molbace** ROC AUC: 75.9 → **80.8**<br>
About equal on the other three datasets, over roughly 3,700 runs.

`PyTorch` `PyTorch Geometric` `Weights & Biases`

</td>
<td width="50%" valign="top">

### [Campus Image to GPS](https://github.com/roeiyosef/Deep-Learning-Image-to-GPS-Project)

Takes one photo of campus and predicts where it was taken.

A fine tuned ResNet50 that combines regression, zone classification and metric learning, trained on a custom set of day and night photos.

`PyTorch` `ResNet50` `Computer Vision`

</td>
</tr>
</table>

**Systems programming coursework:** [SPL 1](https://github.com/roeiyosef/FinalSPL1) and [SPL 2](https://github.com/roeiyosef/SPL2)

## Tools

<img src="https://skillicons.dev/icons?i=python,pytorch,java,c,cpp,ts,js,react,nodejs,mongodb,mysql,docker,git,linux&perline=14" alt="Python, PyTorch, Java, C, C++, TypeScript, JavaScript, React, Node.js, MongoDB, MySQL, Docker, Git, Linux">

<sub>The curves in the banner are the Bernstein basis, the building blocks of the filters in my graph project.</sub>
