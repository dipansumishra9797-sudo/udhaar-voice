# Udhaar Voice
 
A voice-first credit (udhaar) ledger for Indian kirana shopkeepers, vegetable vendors and tea-stall owners. Built for the Scaler x Wispr Flow "India Runs on Voice" hackathon (Livelihoods and small business).
 
The shopkeeper speaks in Hindi, Hinglish or English. The app records credit, records payments, answers balance questions, summarises pending money, drafts WhatsApp/SMS reminders, and speaks every result back.
 
## Run it
 
No build step and no API keys. Open `index.html` in **Chrome or Edge** and allow the microphone. (Brave often blocks speech recognition.) A text box is included as a fallback.
 
For a live link, enable GitHub Pages on this repo (Settings, Pages, deploy from the main branch).
 
## Try these
 
- "Ramesh ji ne 250 rupaye ka saman udhaar liya"
- "Ramesh ne 100 diye"
- "Ramesh ka kitna baaki hai?"
- "Is hafte kiska kitna baaki hai?"
- "Ramesh ko yaad dilao"
- "Galat hai, hatao" (undo)
- "Sunita ne 1500 ka udhaar liya" (asks "sahi hai?" before saving, because the amount is above 1,000)
## How it handles errors
 
- Low speech confidence: nothing is saved, the app says "phir se boliye".
- Amounts above 1,000 rupees are read back and need a "haan".
- Similar names (Suresh/Mahesh): the app asks which one.
- Unknown name: asks whether to save a new customer.
- Spoken numbers such as "dhai sau" (250) and "do hazaar" (2000) are understood. If no amount is heard, nothing is saved.
- Every entry can be undone by voice or button.
## Tech
 
Plain HTML, CSS and JavaScript. Web Speech API for recognition (`hi-IN` or `en-IN`) and speech synthesis. Data stays in the browser's local storage.
 
