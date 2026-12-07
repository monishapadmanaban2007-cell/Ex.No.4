# Ex.No.4-EXP 4 Generate the Prompt and evaluate that for following prompt patterns - Zero-shot Prompting.•	Few-shot Prompting - Chain of Thought -	Persona Pattern - Reverse Prompting - Graph Prompting - Active Prompting
### DATE: 07.12.2026                                                                            
### REGISTER NUMBER : 212225050029
### Aim: To write the prompt for the following prompt types and compare that with different AI tools and evaluate that using any one evaluation method (Ex. Rubrics). Zero-shot Prompting.•	Few-shot Prompting - Chain of Thought -	Persona Pattern - Reverse Prompting - Graph Prompting - Active Prompting 

### Explanation - Any one use case from Unit 5 and write the prompt for that with the unit 2 Prompt types given above.

Procedure:
1.	Define the Scenario and Use Case:
Scenario:
The manufacturing industry is looking to reduce manual monitoring and increase efficiency through automation. The system will utilize IoT devices and embedded controllers to automate equipment, monitor performance, and enable predictive maintenance. The goal is to streamline the production process, minimize downtime, and enhance energy efficiency.
Target Audience:
Manufacturing companies, specifically in sectors like automotive, electronics, and food processing, where automation can significantly improve productivity.

Main Objectives:

•	Improve production efficiency by 30%.
•	Minimize machinery downtime with predictive maintenance.
•	Enable real-time monitoring and remote control of manufacturing systems.
•	Reduce energy consumption by optimizing processes.
 
2.	Identify Prompt Patterns for Each Design Aspect:
Idea Generation Prompts:

Comparative Analysis Prompt
Definition: Asking for a comparison between two or more concepts, often highlighting similarities and differences.
•	"Compare and contrast deep learning and machine learning."
•	"How do renewable and non-renewable energy sources differ?"

Experiential Perspective Prompt:
> 	“As a software engineer, what are the benefits of using cloud computing in your projects?”
>  “From a student’s perspective, describe the challenges of online learning.”

Everyday Functioning Prompts:
*	  “Describe the role of machine learning in everyday apps like YouTube or Netflix."
*	 	“How is encryption used in daily life when sending WhatsApp messages?”

Universal Prompt Structures:
^ 	“Explain [concept] in simple terms with an example.”
^  “Explain the process of [task] step by step.”

Prompt Size Limitations:
&  	“Translate this 5000-word essay into Tamil.”
→ Manageable chunks: “Translate the first 1000 words into Tamil, then continue.”
&  “Give me 50 examples of AI applications.”
→ Adjust for size: “Give me 10 AI applications at a time.”

## INTRODUCTION

Prompt engineering is the process of designing and developing effective instructions to obtain accurate and meaningful responses from Artificial Intelligence systems. It helps users interact with AI tools and generate the required outputs.

Advanced prompt engineering techniques improve the quality of AI-generated responses by providing examples, assigning roles, organizing information, and collecting additional details.

The following seven advanced prompt engineering techniques are studied in this experiment:

1. Zero-shot Prompting
2. Few-shot Prompting
3. Chain-of-Thought Prompting
4. Persona Pattern
5. Reverse Prompting
6. Graph Prompting
7. Active Prompting

## USE CASE

**AI-Powered Customer Support Chatbot**

To design an AI-powered chatbot that assists customers in resolving issues related to product troubleshooting, order tracking, payment problems, product returns, refunds, and general inquiries. The chatbot should handle customer queries efficiently while maintaining a friendly, polite, and conversational tone.

## 1. ZERO-SHOT PROMPTING

**Explanation:**

Zero-shot prompting is a technique in which an AI model is given a direct instruction without providing any examples. The AI generates an answer based on its existing knowledge and understanding.

**Prompt:**

"Design an AI-powered customer support chatbot for an online shopping application. The chatbot should assist customers with product troubleshooting, order tracking, payment issues, product returns, refunds, and general inquiries. Provide simple and accurate solutions to customer problems. Maintain a friendly, polite, and conversational tone. Explain each function with suitable examples."

**Generated Output:**

The AI generates a customer support chatbot description covering all the requested services. It explains how the chatbot handles product troubleshooting, order tracking, payment issues, returns, refunds, and general inquiries.

**Example:**

Customer: Where is my order?

Chatbot: Please provide your order ID so I can help you check the delivery status.

## 2. FEW-SHOT PROMPTING

**Explanation:**

Few-shot prompting is a technique in which a few examples are provided in the prompt to guide the AI in generating similar responses. It helps the AI understand the expected response format and communication style.

**Prompt:**

"Design an AI-powered customer support chatbot for an online shopping application.

Follow these examples:

Example 1:
Customer: Where is my order?
Chatbot: Please provide your order ID so I can help you check the delivery status.

Example 2:
Customer: My payment failed. What should I do?
Chatbot: Please check your internet connection and payment method. You can try the payment again.

Example 3:
Customer: I received a damaged product.
Chatbot: Sorry for the inconvenience. Please visit your order details and check the available return or replacement options.

Now generate responses for the following customer queries:

1. My headphones are not working.
2. When will I receive my refund?
3. How can I change my delivery address?

Maintain the same friendly, polite, and helpful response style."

**Generated Output:**

The AI generates responses based on the given examples and follows the same conversational style.

**Example:**

Customer: My headphones are not working.

Chatbot: Please check whether your headphones are charged and properly connected to your device. Try restarting them and connecting again.

## 3. CHAIN-OF-THOUGHT PROMPTING

**Explanation:**

Chain-of-Thought prompting is a technique that encourages an AI model to consider a problem through intermediate reasoning steps before providing a final answer. It is useful for solving problems that require multiple steps.

**Prompt:**

"A customer contacts an online shopping chatbot because money was deducted from their bank account, but the order was not confirmed.

Analyze the situation step by step. Identify the possible causes, list the checks the customer should perform, suggest safe solutions, and provide a clear final response to the customer. Do not ask for passwords, OTPs, or sensitive banking details. Maintain a polite and helpful tone."

**Generated Output:**

The AI identifies possible reasons such as payment processing delays or transaction failures. It suggests checking the order history and transaction status. If the issue continues, it recommends contacting the payment provider or customer support.

**Example:**

Customer: My payment was deducted, but my order was not confirmed.

Chatbot: Please check your order history and payment status. If the amount was deducted but the order is not confirmed, contact customer support with your transaction reference.

## 4. PERSONA PATTERN

**Explanation:**

Persona Pattern is a prompting technique in which the AI is assigned a specific role or personality. It helps the AI respond according to the responsibilities and communication style of that role.

**Prompt:**

"Act as a professional and experienced customer support executive working for an online shopping company.

Your responsibility is to assist customers with product troubleshooting, order tracking, payment issues, returns, refunds, and general inquiries.

Respond to every customer in a friendly, patient, polite, and professional manner. Use simple English and provide step-by-step solutions.

If you do not know the answer, politely guide the customer to the appropriate support team.

Customer Query: I ordered a mobile phone, but I received a different product. What should I do?"

**Generated Output:**

The AI responds like a professional customer support executive and guides the customer through checking the order details and requesting a return or replacement.

**Example:**

Chatbot: I am sorry for the inconvenience. Please open your order details, select the incorrect product, and check the available return or replacement options.

## 5. REVERSE PROMPTING

**Explanation:**

Reverse prompting is a technique in which the AI works backwards from a desired result to identify or generate the prompt, questions, or instructions needed to achieve that result.

**Prompt:**

"I want to create an AI-powered customer support chatbot for an online shopping application.

The desired chatbot should:

1. Solve product-related problems.
2. Track customer orders.
3. Assist with payment failures.
4. Handle product returns and refunds.
5. Answer general customer questions.
6. Communicate in a friendly and professional manner.

Work backwards from these requirements and generate an effective, detailed prompt that I can use to create this chatbot. Include its role, responsibilities, response style, and limitations."

**Generated Output:**

The AI generates a detailed chatbot development prompt containing its role, objectives, responsibilities, communication style, and limitations.

## 6. GRAPH PROMPTING

**Explanation:**

Graph prompting is a technique in which information is organized using nodes and connections to represent relationships between different concepts or tasks. It helps visualize workflows and relationships clearly.

**Prompt:**

"Create a flowchart-style graph for an AI-powered customer support chatbot used in an online shopping application.

Show the following workflow:

1. Customer starts a conversation.
2. Chatbot welcomes the customer.
3. Customer selects a query category.
4. Chatbot identifies the issue.
5. If the issue is related to product troubleshooting, provide troubleshooting steps.
6. If the issue is related to order tracking, request the order ID and provide the order status.
7. If the issue is related to payment, provide payment assistance.
8. If the issue is related to returns or refunds, explain the procedure.
9. If the issue is a general inquiry, provide the required information.
10. If the issue is unresolved, connect the customer to human support.

Represent the workflow using connected nodes and arrows."

**Generated Output:**

The AI generates a flowchart showing the customer support process, different query categories, chatbot responses, and escalation to human support.

## 7. ACTIVE PROMPTING

**Explanation:**

Active prompting is a technique in which the AI asks relevant questions to collect additional information before generating a more accurate response. It helps the AI understand the customer's problem clearly.

**Prompt:**

"You are an AI-powered customer support chatbot for an online shopping application.

A customer reports that their product is not working.

Before providing a solution, ask relevant questions to understand the problem, such as:

1. What is the product name?
2. When did the problem start?
3. Is the product turning on?
4. Have you tried any troubleshooting steps?

Ask one question at a time. Based on the customer's answers, identify the possible issue and provide suitable troubleshooting instructions in a friendly and simple manner."

**Generated Output:**

The AI asks questions to collect relevant information from the customer and provides a suitable solution based on the answers.

**Example:**

Chatbot: May I know the name of the product?

Customer: Wireless headphones.

Chatbot: Are the headphones turning on?

Customer: Yes, but they are not connecting to my mobile.

Chatbot: Please turn on Bluetooth on your mobile, remove the previously paired device, and try connecting the headphones again.

## COMPARISON OF DIFFERENT AI TOOLS

The same prompts are used in four different AI tools: ChatGPT, Google Gemini, Claude, and Microsoft Copilot.

| Prompt Type | ChatGPT | Gemini | Claude | Copilot |
|---|---|---|---|---|
| Zero-shot | Direct answers | Clear answers | Detailed answers | Concise answers |
| Few-shot | Follows examples | Follows format | Natural responses | Structured responses |
| Chain-of-Thought | Step-based solutions | Logical solutions | Detailed analysis | Organized solutions |
| Persona Pattern | Professional tone | Helpful tone | Natural tone | Formal tone |
| Reverse Prompting | Detailed prompt | Structured prompt | Contextual prompt | Direct prompt |
| Graph Prompting | Workflow representation | Visual organization | Structured workflow | Organized flow |
| Active Prompting | Asks questions | Collects details | Interactive questions | Guided questions |

## EVALUATION USING RUBRICS METHOD

The generated outputs are evaluated using the Rubrics Method. Each criterion is assigned a score from 1 to 5.

**Scoring Criteria:**

5 – Excellent

4 – Very Good

3 – Good

2 – Average

1 – Poor

**Evaluation Criteria:**

1. Accuracy – Correctness of the generated information.
2. Relevance – How closely the response matches the given prompt.
3. Clarity – How easily the response can be understood.
4. Completeness – Whether all required information is included.
5. User-Friendliness – Whether the response is polite and easy to interact with.

### EVALUATION TABLE

| Evaluation Criteria | ChatGPT | Gemini | Claude | Copilot |
|---|---:|---:|---:|---:|
| Accuracy | 5 | 4 | 5 | 4 |
| Relevance | 5 | 5 | 5 | 4 |
| Clarity | 5 | 5 | 5 | 4 |
| Completeness | 5 | 4 | 5 | 4 |
| User-Friendliness | 5 | 5 | 5 | 4 |
| **Total / 25** | **25** | **23** | **25** | **20** |


## CONCLUSION

The seven advanced prompt engineering techniques were studied and implemented using an AI-powered customer support chatbot scenario. Each technique was used to generate different types of responses based on specific instructions. The outputs from ChatGPT, Gemini, Claude, and Microsoft Copilot were compared and evaluated using the Rubrics Method.

This experiment demonstrates how advanced prompt engineering techniques improve AI communication, automate customer support tasks, and provide better user experiences.

# Result: The various types of Prompts are executed successfully with generated the report.
