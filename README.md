🎙️ G-One: AI Personal Voice AssistantWelcome to G-One! 

This is a Python-based, voice-activated artificial intelligence assistant designed to automate your daily desktop tasks. Built using speech recognition and text-to-speech technologies, G-One acts as your virtual companion, capable of answering computational questions, fetching live weather updates, navigating the web, and controlling your operating system—all completely hands-free.

🚀 Key Features🗣️ Voice Interaction: Two-way communication using native speech-to-text (speech_recognition) and text-to-speech (pyttsx3) engines.

🧠 Computational Intelligence: Integrates with the WolframAlpha API to answer complex mathematical, geographical, and general knowledge questions.

🌤️ Live Weather Tracking: Uses the OpenWeatherMap API to fetch and vocalize real-time temperature and humidity data for any city globally.

🌐 Web Automation: Instantly opens specific websites (YouTube, Google, Gmail, Wikipedia, Times of India) or performs general web searches based on your vocal input.

💻 System Control: Can securely log off your Windows session via a simple voice command.

🛠️ Tech StackThis project utilizes Python's robust automation and API request libraries:Speech & Audio:SpeechRecognition - For capturing and converting microphone audio to text via Google's Speech API.pyttsx3 - For offline text-to-speech synthesis (using the Microsoft SAPI5 engine).APIs & Web:wolframalpha - For processing natural language computational queries.requests & json - For fetching and parsing live weather API data.webbrowser - For browser automation.System OS:subprocess & os - For executing system-level commands (like logging off).datetime & time - For time-tracking and script pausing.

Once G-One greets you and says "Listening...", you can use the following voice commands:Command PhraseAction Performed"open youtube" / "open google"Opens the respective websites in your default browser."weather"Prompts you for a city name and reads aloud the live weather data."time"Tells you the current local time."news"Opens the latest headlines from the Times of India."search [query]"Performs a general web search for your query."ask"Triggers WolframAlpha mode. Wait for the prompt, then ask your math or geography question."who are you" / "who made you"Gives a brief introduction and credits the creator."log off" / "sign out"Logs off your Windows PC (giving you a 10-second warning to save work)."stop" / "goodbye"Safely shuts down the G-One assistant.

👨‍💻 Built by Devansh Jigar Upadhyay
