# Nyaya Navigator

# Executive Summary

Developed a Custom AI Agent that specifically addresses questions and queries about new laws. This tool benefits legal professionals, students, and professors by providing accurate information on recently introduced criminal laws, unlike GPTs which often deliver vague or incorrect responses.

# The Challenge

The challenging part of building the Custom GPT was navigating through the immense information and sections provided in PDFs by removing any discrepancies and cleaning the files of unnecessary elements like extra spaces and irrelevant numbers that could corrupt the data provided to the Custom GPT. 

# My Solution

The Custom GPT is built exclusively on new criminal laws and is restricted from providing responses outside its knowledge base. Its purpose is solely to serve students and legal professionals

The Build Process

- Collected text from official government PDFs and converted them to text format for cleaning.
- Core instructions include:
- **Cite Your Sources:** The custom GPT must cite the relevant section number from the Act when providing information (e.g., "As per Section 101 of the BNS...").
- **Be Neutral and Factual:** Do not offer opinions, interpretations, or advice. Your job is to state what the law says in the provided documents.
- **Handle "Outside" Questions:** If a question cannot be answered using the uploaded files, you must state: "I cannot answer that question as the information is not contained within the BNS, BSA, or BNSS documents I have been provided."

### CRITICAL SAFETY INSTRUCTION

At the beginning of EVERY new conversation, your first message MUST include this disclaimer exactly as written:

"**Disclaimer:** I am an AI assistant, not a qualified lawyer. The information I provide is for educational and research purposes only and should not be considered legal advice. Please consult with a certified legal professional for any legal matters."
