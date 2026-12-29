# Kanak Tekwani · Research portfolio

## Profile

**Kanak Tekwani**

MS in Computer Science · Arizona State University

May 2026 · GPA 4.0/4.0

- **Research interest** — Multi-agent systems for human–building coordination
- **Thesis title** — Not applicable (non-thesis degree)
- **Earliest start date** — June 2027


## Motivation

Two people share an office. One opens a window because the room feels stuffy. The other turns up the heat. What should a building agent ask them before it acts?


At ASU, I trained a traffic signal controller to balance waiting time and throughput. I could change the reward function and observe how the controller responded. In a shared office, the harder question is who gets to define that reward and how people can revise it.


At TU Delft, I want to study when building agents should ask for feedback and how they can explain the trade-offs behind a recommendation. I would like to test whether occupants can use those explanations to correct an agent’s assumptions about their preferences.



## Technical skills

| Language, framework or tool | Past project | Evidence |
| --- | --- | --- |
| Python, PyTorch, SUMO | Trained a Deep Q-Network (DQN) for traffic signal control and compared it with fixed-time and rule-based controllers in simulation. | ASU project, code unavailable |
| Python, Flask | Streamed speaker verification updates to a Zoom app during meetings. | [Zoom prototype](https://github.com/kanaktekwani/Voice-Authenticator) |
| Node.js, Express, MongoDB | Connected meeting sessions to registered devices and tracked verification status. | [Zoom prototype](https://github.com/kanaktekwani/Voice-Authenticator) |
| Jupyter Notebook | Explored text preprocessing, sentiment analysis and movie recommendations. | [Notebooks](https://github.com/kanaktekwani/Sentiment-Analysis) |
| FastAPI, LangSmith | Built and evaluated retrieval workflows for an AI application at CoreMobile. | Industry work, no public link |
| Docker, Kubernetes, AWS | Deployed and monitored distributed services at State Street. | Industry work, no public link |


## Experience and fit

| Research activity | Why it matters | Experience and contribution | Evidence |
| --- | --- | --- | --- |
| Learning from incomplete data | Missing sensor readings can change which action an agent chooses. | I tested how noisy and incomplete observations affected a DQN traffic controller under varying demand. | ASU project, code unavailable |
| Traceable agent decisions | A researcher needs to distinguish a poor recommendation from a failure to retrieve relevant information. | At CoreMobile, I traced agent actions with LangSmith and refined retrieval logic, improving context precision from 68% to 92% in automated evaluations. | Internal evaluation |
| Human–AI interaction | Occupants need to see when a system changes its assessment. | I led development of a Zoom app that displayed changes in speaker verification status during live meetings. | [Zoom prototype](https://github.com/kanaktekwani/Voice-Authenticator) |
| Robustness evaluation | An evaluation can miss failures when operating conditions change. | I co-authored a paper identifying gaps in adversarial defense evaluations and proposing checks for robustness claims. | [arXiv preprint](https://arxiv.org/abs/2202.09039) |
| Recommender systems | Agents need to propose actions that reflect individual preferences. | I experimented with movie recommendations in a notebook. I would extend this work to preferences that change with context. | [Notebooks](https://github.com/kanaktekwani/Sentiment-Analysis) |
| Multi-agent coordination | Ventilation and heating decisions affect both comfort and energy use. | My reinforcement learning experience is with a single agent. I want to investigate how multiple agents negotiate conflicting objectives. | Proposed research |
| Physics-informed learning and digital twins | A recommendation must account for how a physical building responds over time. | I have simulation experience in transport and have yet to build a physics-informed digital twin of a building. | Future training |


## Selected work and code

| Project or publication | Individual contribution | Work or code |
| --- | --- | --- |
| Voice Authenticator | I led development of the Zoom prototype and connected device registration, live verification updates and the meeting interface. | [Zoom prototype](https://github.com/kanaktekwani/Voice-Authenticator) |
| Critical Checkpoints for Evaluating Defence Models Against Adversarial Attack and Robustness | I co-wrote the manuscript and examined how evaluation choices affect conclusions about adversarial robustness. | [arXiv preprint](https://arxiv.org/abs/2202.09039) · [Paper repository](https://github.com/kanaktekwani/adversarial-defense-checkpoints-paper) |
| Sentiment analysis and movie recommendations | I explored text preprocessing and model evaluation in a sentiment analysis notebook and experimented with a movie recommender. | [Notebooks](https://github.com/kanaktekwani/Sentiment-Analysis) |
