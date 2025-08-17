# 🛍️ Shopping Agent

A smart **AI-powered shopping assistant** built using Agents SDK and **Gemini API**.  
This agent helps users explore products, discover discounts, and get recommendations in a conversational way.  

---

## ✨ Features
- 🔍 Fetches real-time product data from [template6-six.vercel.app](https://template6-six.vercel.app/api/products).  
- 🤖 AI-powered shopping recommendations.  
- 🆕 Shows the newest arrivals.  
- 💸 Finds products with the best discounts.  
- 🎁 Suggests items for home décor, furniture, and gifts.  
- 💬 Friendly, concise shopping assistant experience.  

---

## 🛠️ Tech Stack
- **Python 3.10+**
- **Agents SDK**
- **Gemini (via OpenAI-compatible API)**
- **Requests**
- **dotenv**
- **Rich (for styled console output)**
- **uv** (for dependency & environment management)

---

## 📂 Project Structure

├── main.py # Main code for the shopping agent

├── .env # Environment variables file


---

## ⚙️ Installation

1. **Clone this repository**
```bash
git clone https://github.com/MehwishRazzak786/shopping-agent.git
cd shopping-agent

2. Setup Environment using uv

uv venv
source .venv/bin/activate   # For Linux/Mac
.venv\Scripts\activate      # For Windows

3. Install dependencies

uv pip install agents requests python-dotenv rich

4. Setup Environment Variables

Create a .env file in the root folder and add your Gemini API key:

GEMINI_API_KEY=your_api_key_here

▶️ Usage

Run the shopping agent:

uv run main.py

Sample output:

🧑 User Prompt: Show me all available products from the store.
🤖 Agent Response: Here are some products with details like price, discount, and category...

🚀 Future Improvements

✅ Add filtering (by price, category, tags).

✅ Support natural language queries for custom shopping needs.

✅ Web-based UI for better user interaction.


👩‍💻 Author

Developed by [Mehwish Razzak]
Feel free to ⭐ this repo if you like the project!

