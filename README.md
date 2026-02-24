# prompt-chaining-task
AI for Developers - Prompt Chaining Task
Overview
This project implements a five-step prompt chain for an intelligent banking
customer support system. The prompt chain processes a customer's free-text
query through multiple reasoning stages to understand intent, classify the
request, extract relevant details, and generate an appropriate response.

## Prompt Chain Steps
1. Interpret customer intent
2. Map the query to possible categories
3. Choose the most appropriate category
4. Extract additional required details
5. Generate a short customer response

## How It Works
The script uses manual prompt chaining, where each AI prompt builds on the
output of the previous step. This approach follows the prompt chaining
technique demonstrated in class.

## How to Run
1. Set your API key as an environment variable:
   - OPENROUTER_API_KEY
2. Run the script:

python prompt-chain.py

3. Modify the test query inside the script as needed.

## Notes
This project was completed as part of the AI for Developers track in
KodeCamp 5x.
