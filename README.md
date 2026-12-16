# 👋 Hey, I'm Mathias Elstrøm

<div align="center">

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=32&duration=3000&pause=1000&color=58A6FF&center=true&vCenter=true&multiline=true&width=900&height=100&lines=Hey%2C+I'm+Mathias+Elstr%C3%B8m+%F0%9F%91%8B;MSc+Computer+Science+%40+NTNU)](https://git.io/typing-svg)

![Profile views](https://komarev.com/ghpvc/?username=WindKunai&style=flat-square&color=58A6FF)

</div>

---

## 🧑‍💻 About Me

```go
package main

import "fmt"

type Developer struct {
    Name        string
    GradYear    int
    University  string
    Degree      string
    Focus       []string
    Thesis      string
    Languages   []string
    CurrentGoal string
}

func main() {
    me := Developer{
        Name:        "Mathias Elstrøm",
        GradYear:    2027,
        University:  "NTNU – Norwegian University of Science and Technology",
        Degree:      "Master's in Computer Science",
        Focus:       []string{"Databases", "Database Systems", "AI/ML", "Computer Vision"},
        Thesis:      "Building a tool for training AI to recognize numerical values and their semantic context",
        Languages:   []string{"C#/.NET", "Go", "Rust", "Python", "MATLAB"},
        CurrentGoal: "Building practical software and machine learning systems.",
    }

    fmt.Printf("Hello, World! I'm %s 👋\n", me.Name)
}
```

---

## 🚀 Featured Project: LeakSeek

**AI-powered visual water leakage detection**

LeakSeek is a computer vision system developed to detect visible water leakage during tank testing. It uses camera images of tank surfaces and trained deep learning models to identify water droplets that may indicate leakage.

The project involved building the image dataset, manually annotating water droplets, experimenting with image processing and feature extraction, and training object detection models. The resulting YOLO models successfully identify water droplets in test images across different tank configurations and surface conditions.

### The system

![LeakSeek tank testing setup](img/tank.jpg)

*Tank setup used to collect images for model training and evaluation.*

### Dataset creation and annotation

A significant part of the project involved collecting and manually annotating images to create labelled training data.

Images were collected using mobile phone cameras and Raspberry Pi Camera Module 3, covering different tank configurations and surface conditions. Water droplets were manually annotated using **CVAT**, producing labelled datasets suitable for object detection training.

![LeakSeek image annotation](img/annotation.png)

*Manual annotation of water droplets in collected images.*

![LeakSeek tank and water annotation](img/annotation%20tank%20and%20water.png)

*Annotated tank images showing water droplets and their surrounding surfaces.*

### Image processing and feature extraction

Water droplets can be difficult to distinguish from their surroundings due to reflections, surface textures, lighting conditions, and low visual contrast. I explored several image-processing techniques to emphasise relevant visual features and make droplets easier to distinguish.

The techniques included:

- **CLAHE:** Contrast Limited Adaptive Histogram Equalization, improving local contrast while limiting excessive amplification of image noise.
- **Edge enhancement:** Boosting image edges to emphasise droplet boundaries and local shape information.
- **Morphological gradient:** Highlighting object boundaries through morphological image operations.
- **Scharr/Sobel gradient magnitude:** Extracting gradient strength to highlight areas with rapid intensity changes.

These techniques were investigated as additional image representations and features for the custom CNN approach.

| Image processing technique | Result |
|:---:|:---:|
| **CLAHE** | ![CLAHE](img/img1_CLAHE.png) |
| **Edge enhancement** | ![Edge enhancement](img/img1_EdgeBoost.png) |
| **Morphological gradient** | ![Morphological gradient](img/img1_MorphGradient.png) |
| **Scharr / Sobel magnitude** | ![Sobel magnitude](img/img1_Scharr_SobelMagnitude.png) |

### Model development and training

I developed and trained two different approaches to image-based water detection:

- **Custom CNN:** A convolutional neural network using RGB image data alongside image-processing features, including Sobel gradient magnitude and edge enhancement.
- **YOLO object detection:** Fine-tuned pretrained YOLO models to detect water droplets as a dedicated object class.

The YOLO approach successfully learned to identify water droplets in test images collected from different tank configurations and surface types.

### Training and detection results

![LeakSeek model training results](img/results.png)

*Training and validation results from model development.*

![YOLO precision-recall curve](img/BoxPR_curve.png)

*Precision-recall curve for the trained object detection model.*

![YOLO F1 curve](img/BoxF1_curve.png)

*F1 confidence curve showing the relationship between confidence threshold and detection performance.*

![YOLO confusion matrix](img/confusion_matrix.png)

*Confusion matrix showing the model's classification results.*

![LeakSeek successful water detection](img/good%20accuracy%20prediction%20showing%20model.jpg)

*Example of a successful water droplet detection by the trained model.*

![LeakSeek water detection predictions](img/predictions.jpg)

*Example predictions showing the model identifying water droplets in test images.*

### Detection examples

The following examples illustrate different detection outcomes, including correct detections, false positives, correct rejections, and missed detections.

| True Positive | False Positive |
|:---:|:---:|
| ![True positive](img/true%20positive%20single%20surface.jpg) | ![False positive](img/false%20positive%20single%20surface.jpg) |
| **True Negative** | **False Negative** |
| ![True negative](img/true%20negative%20single%20surface.jpg) | ![False negative](img/false%20negative%20single%20surface.jpg) |

### Technologies

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![YOLO](https://img.shields.io/badge/YOLO-111F68?style=for-the-badge)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![CVAT](https://img.shields.io/badge/CVAT-00A67E?style=for-the-badge)
![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi-A22846?style=for-the-badge&logo=raspberrypi&logoColor=white)

**Future direction:** Expanding the detection pipeline towards multi-camera monitoring, combining detections across camera streams, and providing alerts when potential leakage is identified.

---

## 🎓 Bachelor's Thesis Spotlight

> **"Annotation Tool for Building Datasets for Fact-Checking Machine Learning Models"**

I've built a **data annotation tool** that produces rich training datasets for ML models — teaching them not just to *see* a number, but to understand **what it means in context** to determine if a claim is truthful or deceptive.

Key challenges I'm tackling:

- 🗄️ **Schema design** — representing diverse numerical domains in a flexible, query-efficient database.
- 🤖 **Dataset engineering** — synthetic and real-world data pipelines for supervised learning.
- 📊 **Context modeling** — capturing units, ranges, and semantic roles alongside raw values.

---

## 🛠️ Tech Stack

### Languages

![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=c-sharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![MATLAB](https://img.shields.io/badge/MATLAB-0076A8?style=for-the-badge&logo=mathworks&logoColor=white)

### Databases & Data

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoft-sql-server&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)

### Tools & Platforms

![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)

---

## 📊 GitHub Stats

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=WindKunai&show_icons=true&theme=github_dark&include_all_commits=true&count_private=true&hide_border=true)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=WindKunai&layout=compact&theme=github_dark&hide_border=true&langs_count=8)

[![GitHub Streak](https://streak-stats.demolab.com?user=WindKunai&theme=github-dark-blue&hide_border=true)](https://git.io/streak-stats)

---

## 🌱 Currently

- 🧹 Creating an autonomous vacuum, running its own server and using computer vision for navigation.
- 🔩 Deepening expertise in **Rust**, specifically OpenGL for rendering and creating 3D models.
- 🗃️ Exploring advanced **database internals** — data mining, query planners, and indexing strategies.
- 🤝 Open to **internships, part-time roles, and thesis collaborations**.

---

## 📫 Let's Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mathias-elstr%C3%B8m-383212262/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:mathiels@stud.ntnu.no)
[![NTNU](https://img.shields.io/badge/NTNU-003087?style=for-the-badge&logoColor=white)](https://www.ntnu.edu/)

---

*"A database is just a story waiting to be queried."*

⭐️ **If something here sparks your interest — let's talk!**
