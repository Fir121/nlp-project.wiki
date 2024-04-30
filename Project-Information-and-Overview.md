## Project Details - GradeScale

Grading essays is a time-consuming task for university professors, often leading to delays in providing feedback to students. Additionally, subjective biases may influence grading consistency. To address these challenges, we aim to develop an automated essay grading system powered by Natural Language Processing (NLP) techniques. This system will enable professors to assess students' essays efficiently, provide timely feedback, and identify areas for improvement, ultimately enhancing the grading process and learning outcomes.

Key features include user authentication to ensure security and privacy, essay submission supporting text or document formats, and rigorous analysis including word count verification, keyword identification, and fact-checking capabilities. Additionally, the system evaluates grammar coherence and vocabulary usage to ensure high-quality assessments. By streamlining the grading process, this system aims to provide timely feedback to students while enhancing grading consistency and ultimately improving learning outcomes.

## Purpose of the Project

Primary: To streamline the essay grading process for university professors while ensuring fairness, consistency, and prompt feedback for students. 

- To develop an automated grading system, reducing the time and effort required for essay assessment.
- Implement NLP algorithms to accurately analyze the content, structure, and coherence of essays.
- Provide timely feedback to students to facilitate their learning process.
- Minimize subjective biases in grading by employing objective NLP-based evaluation techniques.
- Design an intuitive and user-friendly interface for professors to interact with the grading system.

## Team Members

### Client Team
Project Manager - Diya Sharma
<br>Business Analyst - Abhinav
<br>User Experience (UX) Researcher - Abhinav
<br>Quality Assurance (QA) Tester - Aqeel
<br>Documentation Specialist - Faaizah

### Development Team
Project Manager - Mohamed Firas
<br>Team Lead - Prathamesh 
<br>Frontend Developer - Sarah & Prathamesh
<br>Backend Developers - Rahul & Prathamesh
<br>Data Scientist - Mujtaba, Rajdeep, Zubair & Rahul
<br>Tester - Manas
<br>DevOps Engineer - Rehman

## Minimum Viable Product (MVP) Guidance Document for GradeScale

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/hp/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/hp/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{white-space:normal;}
.xl66
	{text-align:center;
	background:#DAF2D0;
	mso-pattern:black none;}
.xl67
	{background:#C0E6F5;
	mso-pattern:black none;}
-->

</head>

<body link="#467886" vlink="#96607D">


Feature | Requirement
-- | --
Core Requirements
User authentication | Mandatory
Essay submission supporting text, Word,   and PDF formats | Mandatory
Rigorous   analysis including word count verification, keyword identification, and   fact-checking | Mandatory
Grammar coherence and vocabulary usage   evaluation | Mandatory
Automatic grading and grading report   generation | Mandatory
Emailing   users about queries submitted in Contact Forms, and Subscription Plans | Mandatory
Subscription and   Usability Features
User subscription plans (Basic, Premium) | Mandatory
User-friendly interface (Designs by   Client Team) | Mandatory
Grading   report generation with detailed feedback - Payment gateway integration for   premium plans | Suggested
Upcoming Features
Automated feedback generation | Future Suggestion
Integration with learning management   systems | Future Suggestion
Adaptive learning algorithms for   personalized feedback | Future Suggestion



</body>

</html>

[Project Tracker](https://docs.google.com/spreadsheets/d/1ETAVsTvPVehRSrrqSo1vKK6NIAq82sBB1m-WVVbuscE/edit#gid=1161341563) 

## Webpages for GradeScale

1. Home: Introduce the GradeScale platform and its features.
2. About Us: Provide information about the company and its mission.
3. Login/Register: User authentication and registration page.
4.  Contact: Contact form for support inquiries.
5. Uploading Page: Essay submission form with upload functionality.
6. Submission Page: Confirmation page after essay submission.
7. Grading Page: Displays grades and feedback for submitted essays.
8. Grading Report: Detailed report on essay analysis and grading.
9. Get Pricing: Subscription plans and pricing information.
10. Terms and Privacy Policy: Legal information.
11. Careers: Information about job opportunities at GradeScale.

## Evaluation Criteria 

Methodologies for Evaluation Criteria:

* Accuracy: Uses a Hugging Face's pre-trained sentence-transformers model (all-MiniLM-L6-v2) to compute the semantic similarity between two text inputs. It converts the input sentences into 384-dimensional vectors using the model, calculates the cosine similarity between these vectors, and then adjusts this raw similarity score into a percentage format with a non-linear transformation.
* Organization: Uses all-MiniLM-L6-v2 to evaluate the organization quality of a given text by measuring the semantic similarity between consecutive sentences. It first splits the input text into sentences, computes their **pairwise cosine similarities** to generate embeddings, and then averages these similarities to provide an overall organization score expressed as a percentage.
* Grammar: Employs the HappyTransformer and nltk libraries for grammar correction and evaluation. It initializes a HappyTextToText model specifically tuned for grammar correction using a T5 transformer model (vennify/t5-base-grammar-correction). The code also uses NLTK's punkt tokenizer to tokenize text and computes the BLEU score to assess the grammatical accuracy of the corrected text.
* Vocabulary: Uses the NLTK library to evaluate the vocabulary richness of a given text. It starts by tokenizing the text, then lemmatizes each word to its base form using WordNetLemmatizer, and removes common stopwords as well as non-alphanumeric words. The vocabulary score is calculated as the ratio of unique words to the total number of words after processing, providing a measure of the text's lexical diversity.
* Punctuation: Utilizes the deepmultilingualpunctuation library to restore punctuation in text and calculate a punctuation score to evaluate how well the original text matches the punctuation-restored text. A function is defined to count punctuation marks using Python's string.punctuation. It then calculates a punctuation score based on the ratio of original punctuation count to corrected punctuation count. If no punctuation is restored, the score is adjusted based on the number of words in the sentence.
* Relevance: Uses the pre-trained model - 'clips/mfaq' to evaluate the relevance of a student's answer to a specified question to a reference answer. The question, inputted answer, and reference answers are encoded into vector embeddings and their cosine similarities are computed, assessing how closely the student's response aligns with the reference in terms of contextual relevance.
* Coherence: Uses pre-trained model, aisingapore/coherence-momentum to evaluate the coherence of two pieces of text (the reference answer and the student-inputted answer). The texts are preprocessed and converted into tensor formats suitable for the model, then compute a coherence score for each text, returning these scores as an array.

## Tech Stack

### Backend 
* Framework: Django - for built-in authentication and ORM capabilities
* Database: MySQL - for storing user authentication data and essay grading information

### Frontend
* JavaScript Framework: React - for building dynamic user interfaces
* CSS Framework: Bootstrap - for styling and layout
* State Management: Redux - for complex state management, if needed

### Version Control
* GitHub - for collaborative development, version control, and code review

### Infrastructure Provisioning and Configuration
* Ansible - for provisioning and configuring infrastructure

### Testing
* Backend Testing: Python's unit test framework for unit testing.
* Frontend Testing: Selenium WebDriver for automated UI testing. 


## Deployment Instructions

1. Sign Up for DigitalOcean: Utilize the free credits available from the GitHub Student Developer Pack to create an account on DigitalOcean.
2. Create a Droplet: Set up a new Droplet, which is a Virtual Private Server (VPS), on DigitalOcean. Choose the specifications that match your application needs.
3. Install Python and Packages: Access your Droplet via SSH & install all the necessary Python packages required for the application.
4. Deploy the Application: Upload the application code to the Droplet. Use the `nohup` command to run your application code in production mode as a background process. This allows the application to continue running even after you disconnect from the server.
5. Access the Application: Initially, access your application through the IP address and specific port number provided by the Droplet.
6. Future Configuration for Domain Name: Once you acquire a domain name, plan to configure it with Nginx on your Droplet to route traffic to your application. This setup will allow you to access the application through a domain name instead of an IP address.

## Testing Guidelines

### Backend Testing: Python's unit test framework for unit testing.
User Authentication: Test user registration, login, and logout functionality.
<br>Grading Model: Validate grading algorithm accuracy and relevance checking functionality.
<br>Database Management: Verify CRUD operations for user data and essay submissions.

### Frontend Testing: Selenium WebDriver for automated UI testing. 
Homepage: Verify layout, navigation links, and content display.
<br>Login/Signup Screens: Validate input fields, form submission, and authentication processes.
<br>Error Handling: Test error messages and validation prompts for invalid inputs.


## Resources & References

Designs:
* [Figma Grade Score Designs](https://www.figma.com/file/aeI1xDkmSGcGHPa2uhND0V/NLP-Assigment?type=design&node-id=0-1&mode=design)

NLP Model:
* [sentence-transformers/all-MiniLM-L6-v2 (Accuracy, Organization)](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2)
* [clips/mfaq (Relevance)](https://huggingface.co/clips/mfaq)
* [aisingapore/coherence-momentum (Coherance)](https://huggingface.co/aisingapore/coherence-momentum)