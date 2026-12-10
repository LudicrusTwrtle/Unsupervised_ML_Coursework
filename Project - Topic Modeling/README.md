# COMP_3705

Project - Topic Modeling
Group 3

Instructions

Objective: 
To identify a real-world use case for topic modeling, collect and source relevant text data, develop code to address the use case, and provide a written explanation including an executive summary and conclusion. 

Problem Statement:
You are to develop your own use case for topic modeling. The use case should involve text data that interests you and should be realistic for a data scientist or machine learning developer. 

Data:
Find or collect data appropriate for your use case. Potential sources include:

    Public datasets, such as those listed in Best Public Datasets for Machine Learning and Data Science by Stacy Stanford, Roberto Iriondo, and Pratik Shukla (published on Towards AI) 
    APIs (e.g., Twitter API)
    Web scraping methods learned in COMP-2040
    Text corpora from NLTK (NLTK Data)

Steps to Completion:
Develop one or more Jupyter notebooks containing code and written content in markdown. The notebooks should contain the sections listed below, indicated with clear headings. Where coding is done, provide comments to explain how it works. Develop this project as if you are creating it for important stakeholders connected to the use case.

    Executive Summary: In 180 to 200 words, provide an overview of the notebooks you developed. Describe the use case, data, preprocessing steps, model development, and main points of the analysis. State which model works best or that none of the models were satisfactory and provide reasons. Describe the topics and explain how the model will address the use case, or if none of the models worked well, state what the next steps should be.

    Preprocessing: Clean and prepare text for LDA and NMF topic modeling. Include steps such as case normalization, lemmatization, stop word removal, and tokenization. 

    Models: Develop code to first vectorize your text data, and then train at least six LDA and six NMF topic models on these vectors. Use clear section headings for each type of model. Record each set of hyperparameters (for both vectorization and the topic models) that you try, and find the perplexity, word-topic table, and document-topic table for each model. Present this information neatly and use it to select your best LDA and NMF models.

    Discussion: For the best LDA and NMF models, present again the perplexity for each, and display the word-topic and document-topic tables. For your best LDA model, create a biplot visualization using the pyLDAvis package and a t-SNE visualization to explore document-topic relationships in lower-dimensional space. Experiment with values of the relevance metric and be prepared to demonstrate this to your instructor. Write a clear description, in your own words, of the abstract topics found by each model and present this information neatly. Discuss which model has done the best job of identifying topics for your use case and justify this by referring to the analysis and visualizations.

    Conclusion: Write a summary specifying which model was chosen (if any) and how it addresses the use case to benefit stakeholders. Restate the quantitative and qualitative reasons for your choice. If none of the models were satisfactory, suggest what could be tried to improve results, or explain why it may not be possible to train a good model for this use case with the available data. 

Note:
Analyze whether the chosen topic model produces meaningful and coherent topics. If the topics are unclear, overlapping, or not useful for your use case, revisit your model by adjusting hyperparameters, changing the number of topics, or experimenting with different vectorization methods. This process of refining, re-running, and re-evaluating the model is iterative. Document all iterations and observations in Markdown. Remember that visualizations, such as pyLDAvis biplots or t-SNE plots of document-topic distributions, can provide helpful insight into topic separation and coherence, but they should be used alongside quantitative evaluation metrics like perplexity, coherence score, or topic interpretability. 

File Naming Convention:
Name your assignment file as follows:
Asg#_Group#_FirstnameLastname1_FirstnameLastname2_FirstnameLastname3
Example: Asg01_Group01_NajmehSaffar_JonZiprick_HosnaSafiarian

Acknowledgment of Group Contributions:
Include a final cell in your notebook titled “Acknowledgment of Contributions.” Clearly list all group members, and have each member indicate whether they are aware of and understand all parts of the work completed, including those they did not personally carry out. Specify the parts of the project each member contributed to, such as data preprocessing, modeling, visualization, or documentation, and highlight any collaborative efforts like reviewing results or interpreting outputs. Be transparent and fair, as grades may be affected if participation was not equitable. Keep the acknowledgment concise while providing enough detail to show each member’s contributions and understanding. 

	
Due on Dec 6, 2026 11:59 PM