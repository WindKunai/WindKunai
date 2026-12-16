&#x20;\<div align="center">

\<!-- Dynamic typing header -->



\<img src="[https://komarev.com/ghpvc/?username=WindKunai&style=flat-square&color=58A6FF](https://komarev.com/ghpvc/?username=WindKunai\&style=flat-square\&color=58A6FF)" alt="Profile views" />

\</div>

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
        Name:       "Mathias Elstrøm",
        GradYear:   2027,
        University: "NTNU – Norwegian University of Science and Technology",
        Degree:     "Master's in Computer Science",
        Focus:      []string{"Databases", "Database Systems", "AI/ML", "Computer Vision"},
        Thesis:     "Building a tool for training AI to recognize numerical values and their semantic context",
        Languages:  []string{"C#/.NET", "Go", "Rust", "Python", "MATLAB"},
        CurrentGoal: "Building practical software and machine learning systems.",
    }
    fmt.Printf("Hello, World! I'm %s 👋\n", me.Name)
}
```

---

## 🚀 Featured Project: LeakSeek

**AI-powered visual water leak detection**

LeakSeek is a computer vision project investigating how machine learning can automate the detection of water leakage during tank testing. The system uses camera images of tank surfaces to identify visible water droplets and potential leakage, reducing the need for continuous manual inspection.

The project involved building image datasets, annotating water droplets, training object detection models, and evaluating their ability to identify leakage across different tank surfaces and environments.

\<div align="center">

\<img src="img/tank.jpg" width="75%" alt="Tank setup used for LeakSeek development" />

*Tank setup used to collect images for model training and evaluation.*

\</div>

### Model training and development

The project explored two approaches to visual detection:

- **Custom CNN:** Developed a convolutional neural network using RGB images alongside image-processing features such as Sobel gradients and edge enhancement.
- **YOLO object detection:** Fine-tuned pretrained YOLO models to detect water droplets as a dedicated object class.

The YOLO approach was used to train models on images collected from different tank configurations, allowing the detection system to identify water droplets under varying visual conditions.

### Dataset and annotation

- Collected images using mobile phone cameras and Raspberry Pi Camera Module 3.
- Built datasets containing both water droplets and non-leakage examples.
- Annotated images using **CVAT**.
- Converted annotations into YOLO-compatible training data.
- Trained and evaluated models using separate training and validation datasets.

### Detection results

The trained object detection models were able to identify visible water droplets in test images, demonstrating the potential of camera-based leakage detection.

\<div align="center">

\<img src="img/results.png" width="85%" alt="LeakSeek model training results" />

*Model training and evaluation results.*

\<img src="img/predictions.jpg" width="85%" alt="LeakSeek water droplet detection predictions" />

*Example predictions from the trained detection model.*

\</div>

### Example detections

\<div align="center">

\<table> \<tr> \<td align="center" width="50%"> \<img src="img/true positive single surface.jpg" width="100%" alt="Correct water droplet detection" /> \<strong>True Positive\</strong> \</td> \<td align="center" width="50%"> \<img src="img/false positive single surface.jpg" width="100%" alt="False positive water droplet detection" /> \<strong>False Positive\</strong> \</td> \</tr> \<tr> \<td align="center" width="50%"> \<img src="img/true negative single surface.jpg" width="100%" alt="Correct rejection of a non-leakage image" /> \<strong>True Negative\</strong> \</td> \<td align="center" width="50%"> \<img src="img/false negative single surface.jpg" width="100%" alt="Missed water droplet detection" /> \<strong>False Negative\</strong> \</td> \</tr> \</table>

\</div>

### Technologies





\


**Further development:** The intended system architecture uses multiple cameras to continuously monitor tank surfaces, combine detection results, and provide timely alerts when potential leakage is identified.

---

## 🎓 Bachelor's Thesis Spotlight

\<div align="center">

> **"Annotation Tool for Building Datasets for Fact-Checking Machine Learning Models"**

\</div>

I've built a **data annotation tool** that produces rich training datasets for ML models — teaching them not just to *see* a number, but to understand **what it means in context** to determine if a claim is truthful or deceptive.

Key challenges I'm tackling:

- 🗄️ **Schema design** — representing diverse numerical domains in a flexible, query-efficient database
- 🤖 **Dataset engineering** — synthetic + real-world data pipelines for supervised learning
- 📊 **Context modeling** — capturing units, ranges, and semantic roles alongside raw values

---

## 🛠️ Tech Stack

\<div align="center">

### Languages





\


### Databases & Data



\


### Tools & Platforms



\


\</div>

---

## 📊 GitHub Stats

\<div align="center">

\<img height="180em" src="[https://github-readme-stats.vercel.app/api?username=WindKunai&show_icons=true&theme=github_dark&include_all_commits=true&count_private=true&hide_border=true](https://github-readme-stats.vercel.app/api?username=WindKunai\&show_icons=true\&theme=github_dark\&include_all_commits=true\&count_private=true\&hide_border=true)" />
\<img height="180em" src="[https://github-readme-stats.vercel.app/api/top-langs/?username=WindKunai&layout=compact&theme=github_dark&hide_border=true&langs_count=8](https://github-readme-stats.vercel.app/api/top-langs/?username=WindKunai\&layout=compact\&theme=github_dark\&hide_border=true\&langs_count=8)" />

\</div>

\<div align="center">



\</div>

---

## 🌱 Currently

- 🧹 Creating an autonomous vacuum, running its own server and using computer vision for navigation
- 🔩 Deepening expertise in **Rust**, specifically OpenGL for rendering and creating 3D models
- 🗃️ Exploring advanced **database internals** — data mining, query planners & indexing strategies
- 🤝 Open to **internships, part-time roles & thesis collaborations**

---

## 📫 Let's Connect

\<div align="center">


\


\</div>

---

\<div align="center">

*"A database is just a story waiting to be queried."*

⭐️ **If something here sparks your interest — let's talk!**

\</div>
