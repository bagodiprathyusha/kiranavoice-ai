# kiranavoice-ai
Voice-first business assistant for India's kirana shopkeepers: record sales, stock and udhaar by speaking in your own language, get profit reports, and find nearby shops on an India map.
🛒 KiranaVoice AI

Voice-first bookkeeping for India's kirana stores. Just speak, in Telugu or English, and KiranaVoice records your sales, tracks your stock and keeps a ledger of customer credit (udhaar). No typing, no spreadsheets.

🔗 Live demo: https://kiranvoice-ai.bytexl.live/

Why KiranaVoice?

India has millions of kirana shops that run on memory, paper notebooks and WhatsApp messages. Existing apps assume the shopkeeper is comfortable typing, reading English and navigating menus. KiranaVoice starts from the way shopkeepers already work: talking.

Features
🎙️ Voice entry – say "Ramesh ki 2 kilo rice, 150 rupees, udhaar" and it is logged
🗣️ Telugu and English – speak in either language, or mix them
💰 Sales tracking – daily and monthly totals at a glance
📦 Inventory – stock updates automatically as you sell; low-stock alerts
📒 Customer credit ledger – who owes what, and since when
📱 Mobile-first – designed for the phone sitting on the shop counter
Example voice commands
You say	What happens
"Sold 2 kg sugar for 90 rupees"	Sale recorded, sugar stock reduced by 2 kg
"Suresh took 5 packets biscuits on credit"	Added to Suresh's udhaar balance
"Suresh paid 200 rupees"	Credit balance reduced by ₹200
"How much rice is left?"	Current rice stock is read back
"Today's total sales"	Day's sales summary

Adjust these to match what your prototype actually supports.

Getting started
Prerequisites
A modern browser with microphone access (Chrome recommended for speech recognition)
List any runtime you use, e.g. Node.js 18+
Run locally
bash
# 1. Clone the repository
git clone https://github.com/<your-username>/kiranavoice-ai.git
cd kiranavoice-ai

# 2. Install dependencies (if your project has any)
npm install

# 3. Start the app
npm start

Then open http://localhost:3000 and allow microphone access.

Deployment

The prototype is deployed on Nimbus. To deploy your own copy, connect this repository to Nimbus and publish.

Project structure
kiranavoice-ai/
├── README.md
├── index.html        # App entry point
├── src/              # App logic (voice parsing, ledger, inventory)
└── assets/           # Icons and images

Update this tree to match your actual files.

Roadmap
[x] Voice-based sales, inventory and credit tracking prototype
[x] Telugu and English support
[ ] More Indian languages (Hindi, Tamil, Kannada, Marathi and others)
[ ] Offline mode for areas with poor connectivity
[ ] WhatsApp / SMS payment reminders for credit customers
[ ] UPI payment integration
[ ] National kirana marketplace: a platform that gives small shops digital tools, online ordering and discovery, in the spirit of Amazon, Meesho, Flipkart and Blinkit but built around neighbourhood stores
Contributing

Contributions are welcome, especially from people who know kirana shops first-hand.

Fork the repo
Create a branch: git checkout -b feature/your-feature
Commit your changes
Open a pull request

Bug reports and feature ideas are welcome in Issues.

License

Choose a license (MIT is a common choice) and add a LICENSE file.

Contact

Built by your name · your email or social link

Made with ❤️ for the shopkeepers who keep India's neighbourhoods running.
