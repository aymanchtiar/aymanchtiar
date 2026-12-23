# Ayman Chtiar

**AI engineer · Newcastle upon Tyne, UK**  
[LinkedIn](https://www.linkedin.com/in/ayman-chtiar-17a74926a/)

I build AI systems for financial services at **coeo UK**. My work has automated customer conversations over chat and email and given customers a way to request documents, make payments and arrange repayment plans. I also build real-time voice agents and tools that help human advisers handle enquiries.

## How I designed a multi-agent system

A customer might call to make a payment, then interrupt to ask for a copy of a document. I designed the system so the conversation can change direction while each specialist agent stays within its remit.

- **Coordinate the conversation.** I connected the OpenAI Realtime API to a Python backend. An orchestration layer built with the OpenAI Agents SDK routes requests to agents for identity checks, payments and documentation. It controls which tools are available on each channel and supports handoffs to a human adviser.
- **Ground answers in policy.** I built a retrieval-augmented generation (RAG) service with SentenceTransformers and Qdrant. It retrieves relevant policy passages so agents can use them when answering customer questions.
- **Test and audit behaviour.** I used 171 targeted tests to validate the voice agent and how it coordinates with other agents. I also built event tracking, transcript recovery and sensitive-data redaction so teams can investigate what happened during a conversation.

## Experience

**Machine Learning Engineer · coeo UK · October 2024–present**  
I take financial services workflows from design through deployment on Azure. I support multilingual conversations and multiple currencies, and troubleshoot production issues across WebSockets, APIs and containers.

**Machine Learning Engineer · Osiris Systems · December 2023–October 2024**  
I worked with manufacturing clients to translate operational requirements into automation. I built training and evaluation pipelines for computer vision models, then integrated the models and sensors with production equipment.

**Machine Learning Consultant · July 2022–December 2023**  
I worked directly with clients to define the problem, agree on a technical specification and validate the resulting model. I adapted solutions as requirements changed, wrote documentation and trained the people who would use them.

## Technical skills

| Area | How I work |
| --- | --- |
| Agent development | I use the **OpenAI Agents SDK** to coordinate specialised agents, define which tools each can call and manage handoffs. I refine prompts and test guardrails against realistic conversations. |
| Backend engineering | I build **Python** services with **FastAPI**, using REST APIs for requests and WebSockets for real-time audio and events. |
| Containers and cloud | **Docker** is my default for packaging and running services across development, testing and production. I use **Kubernetes** to deploy and manage those containers on **Azure**. I also work with AWS. |
| Relational databases | I use **SQL** and **MySQL** to query structured data. I understand how primary and foreign keys relate tables, how joins combine records and how transactions keep related updates consistent. |
| Search and retrieval | I use embeddings, semantic search and reranking to select relevant passages for an agent’s response. |
| Machine learning | I use **PyTorch**, **TensorFlow** and **scikit-learn** for model training and evaluation, with **pandas** and **NumPy** for data preparation and analysis. |

## Selected public projects

| Project | What it explores |
| --- | --- |
| [Smart recycling](https://github.com/aymanchtiar/-Smart-Recycling-A-Dual-Module-CNN-and-YOLOv8) | Combining image classification and YOLOv8 object detection for recycling. |
| [Energy consumption](https://github.com/aymanchtiar/Anomaly-Detection-Energy-Consumption-Demo) | Detecting unusual patterns in energy use. |
| [Route selection](https://github.com/aymanchtiar/-Route-Selection-Optimisation-and-Trafic-Flow-Prediction) | Using traffic flow predictions to choose a route. |

I graduated from Northumbria University with first-class honours in Computer Science with Artificial Intelligence. I speak English, French and Arabic.
