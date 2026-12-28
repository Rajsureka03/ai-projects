# Raj Sureka: AI projects

UX and AI. MS-HCI student at Georgia Tech.

## Projects

### Bill Checker: medical bills and surprise billing
Compares a hospital bill with the insurance explanation of benefits and flags things worth asking about, such as a balance higher than what insurance says you owe, repeated charges, or lines insurance doesn't list. It drafts a polite letter, then checks whether a revised bill really changed. A demo for made-up bills; it does not decide what you legally owe.  
`Python` `Ollama` · [Code](https://github.com/Rajsureka03/bill-checker)

### PII Guard
A chat prototype that catches personal information before it reaches an AI model and explains the risk.  
`Python` `Gradio` `LangChain` · [Code](https://github.com/Rajsureka03/piiguard)

### MedLabel RAG
This one is not finished. One day it should answer questions about medicine using only the official U.S. medicine labels, and show where each answer came from. Right now it can only save the labels and cut them into parts.  
`Python` · Code is private

### Hospital Return Guess: can people check the computer?
**The problem:** A computer can guess who might need to go back to the hospital. But people need to see why, and be able to say "I don't agree."  
This project guesses if a person with diabetes will need to go back to the hospital within 30 days. It says why in short sentences. You make your own guess first, then you can say if you agree. It learned from old hospital records from 1999 to 2008, with no names. It is only okay at guessing. Pick one person who went back and one who didn't. It gives the higher score to the right one about 65 times out of 100. Flipping a coin would get 50. There is also an AI that can say the reasons in other words, and a checker that looks for mistakes. In a test with made-up sentences written by AI, the checker caught all 160 bad ones. But it also said no to 33 out of 100 good ones. So the page uses ready-made sentences unless you ask for the AI. This is a practice project. Don't use it for real health choices. Doctors and nurses have not tried it yet.  
`Python` `scikit-learn` `Ollama` · Code is not shared

### Care Denied: what a Medicare denial letter means
**The problem:** When a Medicare plan says no to care, families have to work out what the letter means and what to do next.  
This project explains some of those letters in plain words: what the letter says, what to do next, who to call, and which federal rule applies. An AI agent searches the federal Medicare rules. Then ordinary code checks its answer and removes any quote that doesn't match the rule word for word. It covers five kinds of refusals and turns away the rest, with places to call. It was tested on made-up letters. One test of 40 letters found 2 serious mistakes, and the limit was zero. After fixes, a new test of 40 fresh letters sorted all 40 correctly, and AI reviewers found no serious mistakes. It still sometimes removes harmless sentences. This is a practice project, not medical or legal advice. No clinicians, lawyers or families have tested it yet.  
`Python` `MCP` `Claude` · [Demo](https://claude.ai/artifact/UhGaWHZWHyZ41iqdQipV22) · Code is not shared

## Team projects

### PII-Strike: a privacy redesign for Claude
A research-based prototype that warns you about personal information before you send it to an AI chatbot, and lets you redact it. A Georgia Tech team class project, not an Anthropic product.  
[Case study](privacy-redesign.md)

### Locus
A generative AI language learning app concept for Apple Vision Pro. Team capstone.

### SoundSync
Matches musicians and bands, with GPT-4o recommendations. Built at UGAHacks.  
`Flask` `MongoDB Atlas` `OpenAI`
