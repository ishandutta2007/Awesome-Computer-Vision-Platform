# Awesome-Computer-Vision-Platform

## Similar Projects to Computer Vision Platforms

**Computer Vision Platforms** provide end-to-end tools for dataset management, annotation (images, video, 3D), data curation, active learning, model training, evaluation, and deployment. Leading commercial platforms include Roboflow, V7 Darwin, LandingLens, SuperAnnotate, Encord, Lightly, FiftyOne, Supervisely, Clarifai, and Nyckel.

Below is a **curated list** of notable platforms and their open-source equivalents. The computer vision ecosystem has excellent open-source coverage — especially for annotation, dataset management, and model training.

## 🏢 SaaS / Hosted Platforms

| Platform | Description | Pricing | Free Tier Limit | Estimated Valuation / Size |
| :--- | :--- | :--- | :--- | :--- |
| **[Clarifai](https://www.clarifai.com/)** | End-to-end AI platform with computer vision model building, training, and deployment. | Pay-As-You-Go with no minimum commitment | Community Plan: 1,000 operations/mo | $350M valuation |
| **[LandingLens](https://landing.ai/)** | Computer vision platform focused on manufacturing and industrial inspection with data-centric AI tools. | Pay-as-you-go starts at $0.01/credit | Explore Plan: 1,000 credits/mo, non-commercial use | $250M valuation |
| **[Roboflow](https://roboflow.com/)** | Popular end-to-end computer vision platform for annotation, dataset management, training, and deployment with strong auto-labeling. | Core Plan starts at $99/mo ($79/mo billed annually) | Public Plan: All data public, up to 2 users, 250,000 images, 15 credits/mo | $180M valuation |
| **[FiftyOne](https://voxel51.com/fiftyone/)** | Dataset visualization, curation, and model evaluation platform (also available as open source). | Custom pricing for Enterprise | Core FiftyOne is open-source and free (no limits) | $140M valuation |
| **[Encord](https://encord.com/)** | Data development platform for computer vision and multimodal AI, with strong active learning and curation. | Custom pricing (contact sales) | None (Open-source Encord Active is free) | $135M valuation |
| **[V7 Darwin](https://www.v7labs.com/)** | Advanced annotation and data operations platform, strong in video, medical, and complex CV workflows. | Custom pricing (contact sales) | None | $85M valuation |
| **[SuperAnnotate](https://www.superannotate.com/)** | Enterprise annotation platform with workforce management, QA, and multi-modal support. | Starts at $62/user/mo (billed annually) / Custom | Free trial / Demo only | $65M valuation |
| **[Supervisely](https://supervisely.com/)** | Full-stack computer vision platform for annotation, training, and deployment (offers community/self-hosted options). | Pro Plan starts at €199/mo | Community Plan: 5 GB storage, 10,000 files, 500 smart tool requests/day | $18M valuation |
| **[Lightly](https://www.lightly.ai/)** | Data curation and active learning platform specializing in selecting the most valuable data for labeling. | Custom pricing (contact sales) | Free Python library (LightlyTrain) with no limits | $13M valuation |
| **[Nyckel](https://www.nyckel.com/)** | Simple, fast platform for training and deploying custom image and text classification models. | Usage-based pricing ($0.005/invoke) | Free Plan: 1,000 invokes/mo | $9M valuation |

## 🔓 Open-Source Software

### Annotation & Labeling Platforms
- **[CVAT](https://github.com/cvat-ai/cvat)** (Computer Vision Annotation Tool) — The leading open-source annotation platform for images, video, and 3D/LiDAR. Supports bounding boxes, polygons, masks, keypoints, tracking, auto-annotation (including SAM), team collaboration, and many export formats. MIT licensed and widely used in production.
- **[Label Studio](https://github.com/HumanSignal/label-studio)** — Highly flexible, open-source multi-modal annotation platform (images, video, text, audio, time-series). Excellent for mixed workflows and custom labeling interfaces. Apache 2.0.
- **[LabelMe](https://github.com/wkentaro/labelme)** — Popular open-source image annotation tool focused on polygonal annotations and classification.
- Other solid options: VIA (VGG Image Annotator), Scalabel, and various specialized lightweight labelers.

### Dataset Management, Curation & Visualization
- **[FiftyOne](https://github.com/voxel51/fiftyone)** — Powerful open-source toolkit for dataset visualization, curation, evaluation, and model analysis. Integrates tightly with annotation tools and training pipelines. One of the best tools for understanding and improving computer vision datasets.
- **[Datumaro](https://github.com/openvinotoolkit/datumaro)** — Open-source dataset management framework for building, transforming, analyzing, and converting computer vision datasets between formats.
- Lightly open-source components / emerging open curation tools for embedding-based data selection.

### Model Training & Frameworks
- **[Ultralytics YOLO](https://github.com/ultralytics/ultralytics)** — Extremely popular open-source framework for object detection, segmentation, and classification with excellent tooling.
- **[MMDetection](https://github.com/open-mmlab/mmdetection)** / **MMSegmentation** / **MMPose** (OpenMMLab) — Comprehensive open-source toolboxes for detection, segmentation, and pose estimation.
- **[Detectron2](https://github.com/facebookresearch/detectron2)** — Facebook AI Research’s powerful object detection and segmentation library.
- **[Hugging Face Transformers + Datasets](https://github.com/huggingface)** + community CV models — Broad ecosystem for training and sharing vision models.

### Typical Open-Source Stack
1. **Annotation** — CVAT or Label Studio
2. **Dataset curation & exploration** — FiftyOne
3. **Format conversion & management** — Datumaro
4. **Training** — Ultralytics YOLO, MMDetection, or Detectron2
5. **Experiment tracking** — MLflow, Weights & Biases (open-source options), or ClearML

This combination gives teams full control over their data, no per-image or per-seat annotation fees, and the flexibility to build highly customized computer vision pipelines.

---

**How to contribute**  
Fork this repository, add a new project (with link + short description + category), and open a pull request.  
Prefer actively maintained open-source projects related to computer vision annotation, dataset management, curation, or model training.

**License**  
This list is public domain / CC0. Feel free to copy into your own awesome list or README.

Star the projects you find useful — open-source computer vision tools empower teams to build high-quality models without vendor lock-in! 🖼️
