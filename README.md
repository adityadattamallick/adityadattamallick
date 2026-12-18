# Aditya Datta · Machine Learning Researcher

I build machine learning systems for audio and medical images, and full-stack apps that put ideas in people's hands.

**Focus:** audio processing · computer vision<br>
**Currently:** Research Assistant working on audio processing and classification<br>
**Based in:** Dhaka, Bangladesh

## Research

- **[Detecting Carious Lesions From Intraoral Photographs](https://doi.org/10.1155/ijod/8369997)** — first author, *International Journal of Dentistry* (Wiley), 2026. A multimodal annotation and segmentation [system](https://github.com/adityadattamallick/cse499-dental-disease-detection) that finds tooth decay in photographs, using YOLOv8, SAM and Gemini.
- **Label Mismatch in YOLO Training for Face Landmarks** — project lead, directed research at North South University, 2025. A study of YOLOv8's limits when generating face meshes from the AFLW2000-3D dataset.

## Selected projects

- **[Sound 3D View](https://3d-sound-visualizer.vercel.app/)** — turns audio files, YouTube links or your mic into a 3D spectrogram you can spin around. *FastAPI, Next.js, three.js*
- **DSA_Vis** — steps through 104 data structures and algorithms with matching C++, Java and Python code. *TypeScript, React, Express*
- **Bookmark Organizer** — removes duplicates, checks for dead links and sorts bookmarks into folders with an LLM. *FastAPI, Next.js*

## About me

```cpp
#include <iostream>
#include <string>
#include <vector>

struct Aditya {
    std::string role      = "Research Assistant";
    std::string education = "B.Sc. in CSE, North South University";
    std::vector<std::string> interests = {"audio", "computer vision", "full-stack AI"};

    unsigned long long knowledge     = 0;  // overflow not expected
    unsigned long long side_projects = 0;  // overflow very likely

    void learn() { ++knowledge; }
    void build() { ++side_projects; }
};

int main() {
    Aditya me;
    for (int day = 1; day <= 365; ++day) {
        me.learn();
        me.build();
    }
    std::cout << "Thanks for stopping by!\n";
}
```

## Stack

![Python, C++, TypeScript, PyTorch, FastAPI, React, Next.js, Docker](https://skillicons.dev/icons?i=python,cpp,ts,pytorch,fastapi,react,nextjs,docker)

📬 **[Connect with me on LinkedIn](https://www.linkedin.com/in/aditya-narayan-datta-mallick/)**
