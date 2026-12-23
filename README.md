# Abu Dhabi Police: AI front desk

This is a closed-source project, so the code isn't here, but I wanted to share what I've built. It's two systems for
helping visitors at a police station, and both run fully locally, with no cloud services involved.

## An AI receptionist

A smart, AI-powered receptionist that helps police station visitors with whatever they need, quickly. It combines
RAG over the station's own knowledge, structured outputs and LLMs, so every answer comes back with the right office,
room number and next step rather than just a paragraph of text.

- **Face scan sign-in.** Visitors are recognised from their already registered facial data and their Emirates ID
  information in Abu Dhabi Police's database. This part is a proof of concept and isn't deployed.
- **A real conversation.** An animated avatar talks with you using speech-to-text and text-to-speech, with its lips
  synced to its voice. You can ask it anything, in English or Arabic.
- **Knows when to hand over.** Each answer says whether a member of staff should step in, and it can point you to the
  right floor and room.

## A touchscreen kiosk

<p align="center">
  <img src="media/kiosk.gif" alt="Filing a cybercrime report on the kiosk, from choosing a language to getting a ticket number" width="720">
</p>

For visitors who want to submit a report or a query themselves, I also built a smart touchscreen kiosk. It works in
**English, Arabic and Urdu**, and walks people through short guided questions instead of a long form. At the end it
writes up a summary of the report and gives them a ticket number to wait with.

<p>
  <img src="media/kiosk-urdu.jpg" alt="The report categories in Urdu" width="49%">
  <img src="media/kiosk-review.jpg" alt="Reviewing a report before submitting it" width="49%">
</p>

Staff pick the reports up from their own dashboard, with a queue, assignments and priority cases.

<p align="center">
  <img src="media/staff-dashboard.jpg" alt="The staff dashboard" width="760">
</p>

## Under the hood

- Local LLMs through Ollama, with a Chroma vector database for the RAG.
- Whisper for speech-to-text and Kokoro for text-to-speech, running on the machine itself.
- The avatar is a 3D model rendered with Three.js, lip-synced to the generated speech.
- Face matching runs on-device with ONNX models, and the search is built to scale: with a million enrolled faces, a
  match takes about 5 milliseconds.
- The receptionist is also set up to run on a service robot, with ROS 2 interfaces for guiding visitors to the right room.

All names, ID numbers and reports in these screenshots are made up.
