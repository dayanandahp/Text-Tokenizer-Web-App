Text Tokenizer Web App

A simple and interactive Streamlit web application that demonstrates text tokenization using two popular NLP libraries: NLTK and spaCy.
The app compares token outputs, counts token frequency, and displays the results in a clean UI.

🚀 Features

✔ Tokenize input text using NLTK
✔ Tokenize using spaCy (en_core_web_sm)
✔ Compare number of tokens from each library
✔ Display token list outputs
✔ Show top 3 most frequent tokens
✔ Display frequency tables for both NLTK & spaCy
✔ Clean Streamlit interface

What is Tokenization?

Tokenization is the process of splitting text into smaller meaningful pieces (tokens), helping machines understand language.
This app visually demonstrates how different NLP tools tokenize the same input.

Screenshots
Example format:
<img width="1420" height="812" alt="Screenshot 2025-11-25 at 6 44 04 PM" src="https://github.com/user-attachments/assets/e39c3fd6-f11f-45b5-be69-db02f92e8391" />
<img width="1420" height="812" alt="Screenshot 2025-11-25 at 6 44 48 PM" src="https://github.com/user-attachments/assets/98cde451-275f-4359-9823-e69df3c84921" />
<img width="1420" height="812" alt="Screenshot 2025-11-25 at 6 44 55 PM" src="https://github.com/user-attachments/assets/0e0a86f2-0904-4c76-ab3f-dc0001f5885c" />
<img width="1420" height="812" alt="Screenshot 2025-11-25 at 6 45 03 PM" src="https://github.com/user-attachments/assets/6cc5b997-47a2-4022-a1a5-2efbe0a3b16e" />
<img width="1420" height="812" alt="Screenshot 2025-11-25 at 6 44 13 PM" src="https://github.com/user-attachments/assets/974ea817-dbc6-4b3d-8b71-904d7df6da0e" />
<img width="1420" height="812" alt="Screenshot 2025-11-25 at 6 45 08 PM" src="https://github.com/user-attachments/assets/368debb9-be11-415c-93c5-4c02c55a2273" />
<img width="1420" height="812" alt="Screenshot 2025-11-25 at 6 44 40 PM" src="https://github.com/user-attachments/assets/5380a243-2036-4b65-8875-55c33ef169b1" />


Installation & Setup
1. Clone the repository
git clone https://github.com/your-username/text-tokenizer-app.git
cd text-tokenizer-app

2. Install dependencies
pip install -r requirements.txt

3. Download NLTK data
import nltk
nltk.download('punkt')
nltk.download('punkt_tab')

4. Download spaCy model
python -m spacy download en_core_web_sm

▶️ Run the Streamlit App
streamlit run app.py
