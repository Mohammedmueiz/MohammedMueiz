![Mohammed Mueiz — Machine Learning, Generative AI and Applied Research in Bengaluru, India](./profile-banner.png)

<p align="center">
  <strong><a href="https://mohammedmueiz.github.io/">Portfolio</a></strong> &nbsp; · &nbsp;
  <strong><a href="https://mohammedmueiz.github.io/Mohammed_Mueiz_AI_Engineering.pdf?v=20261220">Résumé (PDF)</a></strong> &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/mohammed-mueiz-63ab15299">LinkedIn</a> &nbsp; · &nbsp;
  <a href="mailto:mohammedmueiz28@gmail.com">Email me</a>
</p>

I’m an AI and machine learning undergraduate at **HKBK College of Engineering** in Bengaluru. I build AI assistants that run on laptops, experiment with quantum classifiers and develop tools for researchers. I’m open to **internships and full-time roles** in machine learning, generative AI and applied research.

## PHOENIX · A multi-agent voice assistant on a 6 GB GPU

How do you get a voice assistant to read local files, check its answers and recover from errors on a student laptop? My team built PHOENIX with **Python, FastAPI, Ollama and retrieval-augmented generation (RAG)**. I focused on GPU memory and helped implement retries and verification.

- **Local inference.** I ran 4-bit Qwen 3.5 4B on an RTX 3050 by limiting context to 16K tokens and scheduling one GPU-intensive task at a time.
- **Task recovery.** Adding recovery raised task success from **60% to 77%** across 48 runs per configuration, excluding unverified fallback answers.
- **Verification.** In a separate test, the verifier caught **19 of 20** deliberately introduced faults.

[Explore the architecture, screenshots and benchmarks (PDF) →](https://mohammedmueiz.github.io/PHOENIX_Mohammed_Mueiz.pdf)

## Independent projects

### Manuscrypta · Academic typesetting

**Founder & independent developer** · 2026–present · In development

I’m building a tool that reformats research manuscripts to match a reference paper. The prototype uses MiniLM locally to match manuscript sections to the reference layout. In one Word export test, I reduced the height difference between the final two columns from **465 points to 6**.

### AI Shorts · Personalized news reader

**Independent developer** · 2026–present · In development

I’m building a web and mobile reader that ranks AI news by reader interest and generates summaries of about 60 words with the Claude API. Next.js and Expo clients share a Supabase backend.

## Computer vision with my team

**[Hollow](https://github.com/Mohammedmueiz/Hollow) · First prize at NEXORA 2026**<br>
Our four-person team won a 36-hour national hackathon with roughly 90 teams. We built a browser app that tracks 468 facial landmarks with MediaPipe to flag signs of driver fatigue. Our team measured **98% drowsiness detection accuracy** in testing. [Try the live app ↗](https://hollow-app-puce.vercel.app/)

**[SafeVision+](https://github.com/Mohammedmueiz/SafeVision) · CCTV threat detection**<br>
I annotated images in Roboflow and fine-tuned YOLOv11 with Ultralytics on Google Colab and a local NVIDIA GPU. Our Python pipeline flags weapons and fights and sends incident snapshots through the Telegram API. We estimated **95% detection accuracy** on real-world footage.

**StreetLens · Civic reporting**<br>
We’re developing a Flutter app that uses YOLO and OpenCV to identify potholes, road damage and garbage so residents can report issues to local authorities.

## Independent research

**BLQRL · Lung cancer classification** — Manuscript in preparation

I compared **11 classical and quantum model configurations** using DNA fragment profiles and features extracted from CT scans. Logistic regression achieved the highest AUROC, **0.766 on 20 held-out patients**, in this exploratory benchmark.

## Experience and leadership

- **Quantum Computing Intern, HKBK College of Engineering** · 2025–2026<br>
  I built and simulated quantum circuits in Qiskit and PennyLane. I implemented variational quantum classifiers and quantum support vector machines to explore hybrid learning with quantum kernels.
- **AI Ambassador, HKBK College of Engineering** · 2025–present<br>
  I organize hackathons, promote campus AI initiatives and represent the college at technical events.

## Education and training

**HKBK College of Engineering, Bengaluru** · Expected 2027<br>
B.E. in Artificial Intelligence and Machine Learning · CGPA 7.5/10 through Semester 6

**Indian Institute of Technology Dharwad (IIT Dharwad)** · October 2026–September 2027 (expected)<br>
Artificial Intelligence Technocrat, a one-year training programme under PM VIKAS. Coursework and practical assignments cover machine learning, computer vision, natural language processing, object-oriented programming, data structures and algorithms in Python, computer networks and employability skills.

## Technical skills

| Area | Languages and tools |
| --- | --- |
| Programming | Python, SQL, Java, C++, JavaScript |
| Machine learning | PyTorch, TensorFlow, scikit-learn, OpenCV |
| Generative AI | Retrieval-augmented generation (RAG), LangChain, LangGraph, FAISS, Ollama, MCP |
| Quantum computing | Qiskit, PennyLane |
| Cloud and development | AWS, Azure, Google Cloud, Docker, Kubernetes, GitHub Actions, Linux |

## Selected credentials

- **AWS Data Analytics (FSP)** · NASSCOM FutureSkills Prime · November 2026 · Gold, **100/100** on the assessment
- **Deep Learning, NLP and Artificial Intelligence** · NASSCOM FutureSkills Prime · October 2026

---

For roles or research collaborations, reach me at [mohammedmueiz28@gmail.com](mailto:mohammedmueiz28@gmail.com).
