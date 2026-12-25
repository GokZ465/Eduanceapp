# Eduance — A Guided Learning App for New Programmers

**Flutter · Firebase · Dialogflow · YouTube integration**

Eduance was created by **Gokul Eswaran** and **Kiran Vishwak** for **TekSpark'21**, a national-level hackathon hosted by Karpagam Institute of Technology, Coimbatore (October 2021). The team received a **runner-up** award.

## The problem

People getting started with programming face a fragmented learning experience: roadmaps, tutorials, exercises, and communities are scattered across many platforms. Eduance explores how to bring beginner-friendly learning paths together in one mobile application.

## What we built

- Guided programming roadmaps and curated learning materials
- Learning resources, coding questions, and project discovery
- Embedded video playback via YouTube Player iFrame
- Conversational learning support through Dialogflow integration
- Firebase Authentication and Cloud Firestore integration
- Learner-facing progress, authentication, and profile screens

## Product walkthrough

| Authentication | Home | Assistant |
| --- | --- | --- |
| <img src="Authentication.gif" width="200" alt="Eduance authentication screen" /> | <img src="Home Screen.gif" width="200" alt="Eduance home screen" /> | <img src="Eduance Bot.gif" width="200" alt="Eduance conversational assistant" /> |

| Video learning | Profile |
| --- | --- |
| <img src="Youtube API.gif" width="200" alt="Embedded video learning" /> | <img src="Profile Page.gif" width="200" alt="Learner profile" /> |

## Technical stack

| Layer | Technologies |
| --- | --- |
| Mobile application | Dart, Flutter |
| Authentication | Firebase Authentication |
| Data | Cloud Firestore |
| Conversational support | Dialogflow |
| Video learning | YouTube Player iFrame |

See [`pubspec.yaml`](pubspec.yaml) for the exact dependency versions used by this project.

## Getting started

This is a **2021 hackathon project** using older Flutter and Firebase dependencies; upgrading dependencies may be necessary on current SDKs.

```bash
git clone https://github.com/GokZ465/Eduanceapp.git
cd Eduanceapp
flutter pub get
flutter run
```

A valid Firebase project and applicable platform configuration may be needed. Do not commit new credentials or production user data.

## Team and attribution

- [Gokul Eswaran](https://github.com/GokZ465)
- [Kiran Vishwak](https://github.com/Vishwak-Kiran)

See the [MIT license](LICENSE). This was a hackathon prototype; claims about production-scale usage or learning outcomes are not independently established.
