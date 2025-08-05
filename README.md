# AI-Introduction-Assignment
Week 1 Assignment: Build a Cryptocurrency Advisor Chatbot Theme: "Your First AI-Powered Financial Sidekick!" 
🌟  Objective  Create a rule-based chatbot that analyzes cryptocurrency data and provides investment advice based on profitability (e.g., price trends) and sustainability (e.g., energy efficiency, project viability).
What You’ll Learn

✅ Basics of AI-driven decision-making.
✅ How to design conversational logic.
✅ Simple data analysis for crypto trends.

Tools & Resources

Language: Python (beginner-friendly).

Libraries: Use if-else logic or ChatterBot (optional) for conversation flow.

Data: Predefined crypto datasets (provided below).

Platform: Code in Google Colab, Jupyter Notebook, or any IDE.

## answer 
1.Set up your chatbot welcome message
 print("👋 Hi! I’m your Crypto Sidekick. Ask me about any crypto to get advice!")

 Take user input
python
Copy
Edit
user_input = input("Which crypto are you interested in? (BTC, ETH, DOGE): ").upper()
3. Search crypto from dataset
python
Copy
Edit
selected_crypto = next((c for c in cryptos if c["symbol"] == user_input), None)
4. Apply decision logic (profitability + sustainability)
python
Copy
Edit
if selected_crypto:
    print(f"\n📊 Analyzing {selected_crypto['name']}...\n")
    
    # Profitability advice
    if selected_crypto["price_trend"] == "up":
        print("💰 Profitability: This crypto is trending UP. Could be a good time to buy.")
    else:
        print("📉 Profitability: Price is going down. You might want to wait.")

    # Sustainability advice
    if selected_crypto["energy_usage"] == "high":
        print("⚠️ Sustainability: High energy usage — not very eco-friendly.")
    elif selected_crypto["energy_usage"] == "medium":
        print("🌿 Sustainability: Moderate energy usage.")
    else:
        print("✅ Sustainability: Low energy usage — good for the planet!")

    # Viability advice
    if selected_crypto["project_viability"] == "strong":
        print("🔒 Project Status: This project has a strong future outlook.")
    else:
        print("⚠️ Project Status: This project is currently unstable. Be cautious.")
else:
    print("🚫 Sorry, I don't have info on that cryptocurrency.")
🔄 Sample Output
vbnet
Copy
Edit
👋 Hi! I’m your Crypto Sidekick. Ask me about any crypto to get advice!
Which crypto are you interested in? (BTC, ETH, DOGE): ETH

📊 Analyzing Ethereum...

📉 Profitability: Price is going down. You might want to wait.
🌿 Sustainability: Moderate energy usage.
🔒 Project Status: This project has a strong future outlook.
✅ Deliverable Checklist
 Rule-based logic using if/else

 Input/output for chatbot experience

 Advice based on both profitability & sustainability

 Code written in Python using Colab/Jupyter/IDE

⭐ Bonus Ideas (Optional)
Add emojis and colors for fun

Allow user to ask follow-up questions

Expand dataset with more cryptos

Export advice to a text file or display charts



