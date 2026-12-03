---
title: "Paper Review"
weight: 50
draft: false
---

# Paper Review

**To prepare for your exams, we recommend...**
- review your syllabus tracker
- create flash cards for the vocabulary
- re-do the questions from your previous summatives
- re-do the questions from the previous practice test 
- re-do the [intro quizzes](https://docs.google.com/presentation/d/1J3lvZmKEckOHwDu49L2bjtEJawEr5fnfeg0Hb3N_dnw/edit?usp=sharing)
- review the [Summative Tips Document](https://docs.google.com/document/d/17d-3OemFpOZ9m083nm-FPLA6xUdWmzrfumSWKpKCxHU/edit?usp=sharing)
- CodeHs Exercises
- InThinking Worksheets
- Hachette Textbook (Review Questions & Exam Practice Questions) | Answers are [here](https://drive.google.com/drive/folders/1-4x9_fYH2rnm8LTWsh6PQlUmQUzTIJDj)

<!-- 
**Mock Spring 2026**

SL
- Paper 1 (75m, 50 marks)
    - A1.2.1 Describe the principal methods of representing data.
    - A2.4.4 Describe the process of encryption and digital certificates
    - A3 Databases
- Paper 2 (75, 50 marks)
    - B1 Computational thinking
    - B2 Programming
    - B3 Object-oriented programming
    
HL
- Paper 1 (2 hrs, 80 marks)
    - A1.2.1 Describe the principal methods of representing data.
    - A1.4 Translation
    - A2.4.4 Describe the process of encryption and digital certificates.
    - A3 Databases
    
- Paper 2 (2 hrs, 80 marks)
    - B1 Computational thinking
    - B2 Programming
    - B3 Object-oriented programming
    - B4 Abstract data types
        - except for B4.1.4 & B4.1. 6 -->


---

## Whats on the G12 Mocks 

***SL Paper 1 (75m, 50 marks)***

    - A1.2 Data representation and computer logic
    - A2.4.4 Describe the process of encryption and digital certificates
    - A3 Databases
    - A4 Machine Learning
    - Case Study

***SL Paper 2 (75, 50 marks)*** 

    - Theme B *(whole thing)*
 
    
***HL Paper 1 (2 hrs, 80 marks)***

    - A1.2 Data representation and computer logic
    - A1.4 Translation
    - A2.4.4 Describe the process of encryption and digital certificates
    - A3 Databases
    - A4 Machine Learning
    - Case Study

***HL Paper 2 (2 hrs, 80 marks)***

    - Theme B *(whole thing)*



---

> Here are EVEN MORE example questions.


## Paper 1 Practice Questions (Theme A: Concepts of Computer Science)

### [A1.2 Data representation and computer logic]

**IP addresses are stored 128-bit binary numbers, but are displayed to the network administrator in hexadecimal format.**

<div style="margin-left: 20px">


State the hexadecimal equivalent of the following binary number: 11011111. **[1]**

{{< expand "Answer" >}}
- Award [1 max]:  
- DF  
{{< /expand >}}



State the hexadecimal equivalent of the binary number 11111011. **[1]**

{{< expand "Answer" >}}
- Award [1 max]:  
- FB  
{{< /expand >}}


State the hexadecimal representation of the binary number 10001010. **[1]**

{{< expand "Answer" >}}
- Award [1 max]:  
- 8A  
{{< /expand >}}


State the hexadecimal equivalent of the binary number 10011110. **[1]**

{{< expand "Answer" >}}
- Award [1 max]:  
- 9E  
{{< /expand >}}


Calculate the denary (base 10) equivalent of the hexadecimal number BF. **[2]**

{{< expand "Answer" >}}
- Award [2 max]:  
- 11 × 16 + 15  
- 191  
- Allow solution via binary route 1 mark for working, 1 mark for answer.  
- Allow both marks if correct answer given.  
{{< /expand >}}


State the binary equivalent of the denary number 89. **[1]**

{{< expand "Answer" >}}
- Award [1 max]:  
- 01011001 OR 1011001  
{{< /expand >}}


State the binary equivalent of the denary number 37. **[1]**

{{< expand "Answer" >}}
- Award [1 max]:  
- 00100101 OR 100101 OR 0100101  
{{< /expand >}}


Calculate, showing your working in each case: the binary (base 2) value of the denary (base 10) number: 105. **[2]**

{{< expand "Answer" >}}
- Award [2 max]:  
- Award [1] for showing workings.  
- (0)1101001  
{{< /expand >}}


Calculate, showing your working in each case: the hexadecimal (base 16) value of the denary (base 10) number: 200. **[2]**

{{< expand "Answer" >}}
- Award [2 max]:  
- Award [1] for showing workings.  
- C8  
{{< /expand >}}

</div>

---

**Each pixel on a computer screen has three colour values associated with it: red, green and blue. The range for each of the three colour values is from 0(10) to 255(10). Colour values can also be represented in hexadecimal. For example, the colour blue can be represented in hexadecimal as 0000FF.**


<div style="margin-left: 20px">

(a) State the binary representation of the colour blue. **[1]**

{{< expand "Answer" >}}
- Award [1 max]:  
- 000000000000000011111111  
{{< /expand >}}


b) State the number of colours that can be represented in each pixel on the computer screen. **([1]**

{{< expand "Answer" >}}
- Award [1 max]:  
- 224 / (28)3 / 2563  
- 16.8 million / 16,777,216  
{{< /expand >}}

</div>

---

**Colours are represented by a computer as a combination of the three primary colours: red, green and blue. Numerical values are used to represent the different shades of each primary colour. These values range from 0 to 255 in decimal, or 00 to FF in hexadecimal.**

<div style="margin-left: 20px">

(a) State why hexadecimal numbers are frequently used in computing. **[1]**

{{< expand "Answer" >}}
- Award [1 max]:  
- Hexadecimal numbers are used for shorter representation of data because a (modern) byte can be represented exactly by two hexadecimal digits.  
- Hexadecimal numbers are used for shorter representation of data, because computers store and handle binary digits, and four binary digits make one hexadecimal digit.  
{{< /expand >}}


(b) State the number of bits used to represent a non-primary colour, such as yellow. **[1]**

{{< expand "Answer" >}}
- Award [1 max]:  
- 24  
{{< /expand >}}



(c) State the maximum number of colours that can be represented in a computer pixel. **[1]**

{{< expand "Answer" >}}
- Award [1 max]:  
- 256 × 256 × 256 / (28)3 / 224  
- 2563  
- 16 777 216  
{{< /expand >}}

</div>

---

### [A3 Databases]

**WineForAll is a retailer that sells wine in its stores. Each store sells wine from a number of vineyards. <br> The following extract from the Wine file contains unnormalized data.**

| NameOfWine | Vineyard | Description | UnitPrice | Region | StoreID | StockQty |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Chardonnay | Stormy Bay | 2015, Dry, 13% | $19.99 | Gisborne | 1 | 45 |
| Sauvignon Blanc | Stormy Bay | 2017, Dry, 12% | $29.99 | Gisborne | 2 | 20 |
| Sauvignon Blanc | Stormy Bay | 2017, Dry, 12% | $29.99 | Gisborne | 1 | 45 |
| Pelorus | Stormy Bay | 2016, Brut, 14% | $34.99 | Gisborne | 1 | 10 |


<div style="margin-left: 20px">

(a) Define the term record. **[1]**

{{< expand "Answer" >}}
*Award [1 max].*

- A record is one row in a table;
- All of the fields relating to item of information; 
{{< /expand >}}

(b) Identify the steps to create a query to find the vineyards and names of fruity wines where the quantity in stock is between 25 and 35 bottles. **[3]**

{{< expand "Answer" >}}
Fields and Table: Vineyard and NameOfWine FROM Wine;
Criteria: StockQty >= 25 AND StockQty <= 35; note: allow >25, <35
Description: Fruit is extracted from the field.
(Do not award the mark if Description = Fruity)

SELECT Vineyard, NameOfWine FROM Wine
WHERE (StockQty >= 25 AND StockQty <= 35)
AND Description LIKE ‘*Fruity*’;

*Accept other versions*
{{< /expand >}}

(c) Construct the 3rd Normal Form (3NF) of the unnormalized Wine file. **[6]**

{{< expand "Answer" >}}
*Award [6 max].*

Example of solution (accept different names for tables)

Vineyard (<u>Vineyard</u>, Region)
Wine (<u>WineID</u>, Wine, Vineyard*, Year, Flavour, APV, UnitPrice)
Stock (<u>StoreID</u>, <u>WineID</u>*, StockQty)

Vineyard table e.g. Vineyard (<u>Vineyard</u>, Region)
Award [1] for primary key. Either Vineyard or VineyardID.

Wine table e.g. Wine (<u>WineID</u>, Wine, Vineyard*, Year, Flavour, APV, UnitPrice)
Award [1] for primary key WineID or composite Wine/Vineyard
Award [1] for identifying the foreign key (Vineyard)
Award [1] for splitting the three description fields

Stock table e.g. Stock (<u>StoreID</u>, <u>WineID</u>*, StockQty)
Award [1] for composite key StoreID/WineID or Store/Wine/Vineyard
Award [1] for WineID or equivalent key shown as foreign key

Note: Should candidates provide other reasonable solutions, please contact your team leader.
{{< /expand >}}

(d) Outline why a single-field primary key is not always an appropriate solution for normalized databases. **[2]**

{{< expand "Answer" >}}
*Award [2 max].*

- Relationship 1-1 might not exist;
- Which means a single-field PK might not uniquely identify a record;
So a composite key is needed made up of 2 or more fields;
Allow any suitable example;
{{< /expand >}}

</div>

---

### [A4 Machine Learning]

### ML SL Questions

**A school is considering using a machine learning system to analyse student attendance data.**

<div style="margin-left: 40px">

(a)  Explain one strategy the school could use to address privacy concerns about using machine learning on student data. **[3]**

{{< expand "Answer" >}}
Award [3 max] for any one strategy explained:

**Sample answers:**

**Strategy 1: Data anonymization/pseudonymization**
- Remove or mask personally identifiable information (e.g. names, student ID numbers) before the data is used to train or run the model.
- This reduces the risk that a data breach could expose individual students' identities.
- The school can still gain useful insights from patterns in the data without needing to link results back to a specific student.

**Strategy 2: Obtaining informed consent**
- Inform students and/or parents about what data is being collected and how it will be used before collecting it.
- Give students/parents the option to opt out of having their data used in the machine learning model.
- Helps build trust and supports compliance with data protection regulations (e.g. GDPR, FERPA) that require consent for processing personal data.

**Strategy 3: Restricting access and data governance**
- Limit access to the raw student data to only the staff who genuinely need it for the project.
- Use strong security measures, such as encryption and access controls, to protect stored data from unauthorized access.
- Set clear data retention policies, deleting the data once it is no longer needed for the model's stated purpose.
{{< /expand >}}

</div>

---

**A bus company wants to use machine learning to predict passenger flow on each route, using historical journey data such as time of day, day of week and past ticket sales.**

<div style="margin-left: 40px">

(a) Identify two factors that determine the need for increased processing power in a machine learning model for the given scenario. **[2]**

{{< expand "Answer" >}}
Award [2 max]:
- Dataset size/data volume.
- Model/algorithm complexity.
- Real-time prediction requirements.
- Number of features/dimensionality of the input data.
- Frequency of model retraining.
- Ensemble methods.
- Hyperparameter tuning.

*Note: Technically correct responses drawing on HL content, such as dimensionality or hyperparameter tuning, are credited.*
{{< /expand >}}

The bus company is now introducing automated fare enforcement, where a machine learning model automatically detects likely fare evasion and flag passengers for penalties, without requiring a human inspector. Concerns have been raised that the model may flag certain groups of passengers more often than others.

(b) Explain one strategy a transport authority could use to address algorithmic bias in automated fare enforcement. **[3]**

{{< expand "Answer" >}}
Award [3 max]. Award [1] for any one strategy. Award [2] for further expansion:

**Audit:**
- Regularly test the model's fare enforcement decisions across different passenger groups.
- Compare flagging rates by age, ethnicity, or route for disproportionate outcomes.
- Retrain or adjust the model if biased patterns are found.

**Data diversity:**
- Train the model using data from a wide, representative range of passengers and routes.
- Avoid over-relying on historical enforcement data that may reflect past biased targeting.
- This helps the model learn fair patterns instead of repeating old biases.

**Human oversight:**
- Require a human reviewer to confirm any automated fine before it is issued.
- This allows unusual or borderline cases to be checked before action is taken.
- Reduces the risk of a biased decision directly harming a passenger.

**Transparency:**
- Clearly explain to passengers how the fare enforcement system makes its decisions.
- Publish information on what data the model uses and how it is trained.
- This allows the system to be scrutinized and builds public trust.

**Appeals process:**
- Give passengers a clear, accessible way to challenge a flagged fine.
- Ensure appeals are reviewed by a human rather than the same automated system.
- This provides a safeguard against wrongful or biased penalties.

**Ethics committee:**
- Set up an independent committee to oversee the fairness of the fare enforcement system.
- The committee reviews audit results and investigates complaints of bias.
- It can recommend changes to the model or halt its use if serious bias is found.
{{< /expand >}}

</div>

---

**A hospital uses a supervised learning algorithm for diagnosis.**

<div style="margin-left: 40px">

(a) Identify two factors that might determine the need for an increase in processing power for this supervised learning algorithm. **[2]**

{{< expand "Answer" >}}
Award [2 max]. Award [1] per point:
- Dataset size/data volume/number of features.
- Algorithm/model complexity.
- Feature engineering.
- Hyperparameter tuning.
- Real-time requirements.
- Ensemble methods.
{{< /expand >}}

An article about algorithmic bias in machine learning appeared in a national newspaper. Some of the hospital’s patients became concerned about the ethics of using supervised learning for diagnosis.

(b) Outline one strategy the hospital could use to address patients’ concerns. **[2]**

{{< expand "Answer" >}}
Award [2 max]. Award [1] per point, from any section:

**Audit:**
- Carry out independent audits to check for algorithmic bias.

**Validate:**
- Run validations to ensure that the algorithm is not biased.
- Cross-reference diagnosis with human diagnosis.

**Public disclosure:**
- Inform patients about the algorithm and its limitations.
- Provide informed consent forms for patients to sign.

**Committee:**
- Set up an oversight committee to approve the use of machine learning.
- Any significant change to algorithms or datasets requires committee approval.
- Have a patient representative on the committee.
{{< /expand >}}

</div>

---

### ML HL Questions



**A retail company is evaluating supervised learning models to forecast product demand using historical sales data. As part of this work, the data team trialled a k-nearest neighbours (k-NN) model, adjusting its hyperparameters to try to improve accuracy.**

<div style="margin-left: 40px">

(a) State one hyperparameter of a k-NN learning model. **[1]**

{{< expand "Answer" >}}
Award [1 max]:
- Number of neighbours ($k$).
{{< /expand >}}

The historical sales data contained missing entries, which needed to be cleaned before the models could be trained.

(b) Identify one data cleaning technique used to handle the missing values. **[1]**

{{< expand "Answer" >}}
Award [1 max]:
- Imputation (e.g. replacing missing values with the mean, median or mode of the dataset).
- Deletion/removing records or rows that contain missing values.
- Predictive modelling to estimate and substitute missing values.

*Note: Accept any one valid technique specifically used to handle missing data.*
{{< /expand >}}

The team evaluated the k-NN model's performance using an F1 score.

(c) Outline the purpose of the F1 score when evaluating the k-NN model. **[2]**

{{< expand "Answer" >}}
Award [2 max]. Award [1] for identifying the purpose of the F1 score. Award [1] for expansion:
- The F1 score combines precision and recall into a single balanced metric; allowing the team to assess whether the demand forecasting model performs well across both false positives and false negatives.
- The F1 score is the harmonic mean of precision and recall; a model with a high F1 score correctly predicts demand without systematically over- or under-forecasting.
- Provides a single measure for comparing multiple forecasting models; enabling the team to select the model that best balances precision and recall for retail demand prediction.
- A low F1 score indicates poor overall model performance; signalling the need for retraining, data rebalancing or hyperparameter tuning.
{{< /expand >}}

The team first tested linear regression as a baseline model to predict future sales from the historical data. However, linear regression struggled to capture seasonal variation in the sales data, so the team also trialed other alternate models.

(d.i) Describe how linear regression could be used to predict future retail sales. **[3]**

{{< expand "Answer" >}}
Award [3 max]. Award [1] per point:
- Historical sales/transaction data (e.g. past sales by date, product or store) are used as the independent variable(s)/predictor(s) to train the linear regression model.
- Future sales/demand is the dependent/response variable that the model aims to predict.
- A regression equation ($y = mx + c$) is fitted to the historical data to model the linear relationship between the predictor(s) and predicted sales.
- The slope of the regression line indicates how a unit change in the independent variable (e.g. time period or sales quantity) affects the predicted future sales.
- The intercept provides the baseline predicted sales value when the independent variable equals zero.
- The model generates a continuous output — such as predicted sales volume or revenue — for a given input.
- The goodness of fit, assessed using $r^2$, indicates how well the model explains variation in the historical sales data.
{{< /expand >}}

(d.ii) Justify why the retail company would choose an alternative model over linear regression for demand forecasting. **[3]**

{{< expand "Answer" >}}
Award [3 max]. Award [1] for identifying a limitation of regression or an advantage of an alternate model. Award [1] for justification linked to the source material. Award [1] for a further valid point with supporting evidence:
- Linear regression assumes a linear relationship between variables, so it cannot capture the seasonal/non-linear patterns present in the sales data.
- An alternative model may be better suited to modelling these non-linear or seasonal patterns, potentially improving forecast accuracy.
- More accurate forecasts directly benefit the business (e.g. reduced over/understocking, better staffing decisions), which justifies the cost of trialling an alternative.
- However, the choice should be evidence-based — justified by comparing evaluation metrics (e.g. F1 score) between models — rather than assumed, since an alternative model is not automatically better and may bring its own drawbacks (e.g. overfitting, reduced interpretability).

Accept any other valid justification grounded in the scenario.
{{< /expand >}}

(e) Discuss whether the retail company should deploy an AI-powered demand forecasting system. **[5]**

{{< expand "Answer" >}}
Award [5 max]. The following points might be considered:
- **Benefits of AI deployment:** Improved demand forecasting accuracy, reduced stock wastage, better supply chain efficiency and competitive advantage.
- **Staffing implications:** Automation of forecasting decisions may reduce the need for human analysts, raising concerns about job displacement and the ethical obligation to support affected employees.
- **Customer privacy:** Using historical sales data that may contain personal customer information raises privacy and consent concerns, including compliance with data protection legislation.
- **Overfitting risk:** As identified in the source material, overfitting on training data could lead to unreliable forecasts that undermine business decisions.
- **Data quality concerns:** Missing entries and inconsistent formats in historical sales data reduce model reliability and may produce biased outcomes.
- **Ethical guidelines:** The importance of continually reassessing ethical guidelines as AI is integrated into retail operations and decisions affecting people are automated.
- **Transparency and accountability:** Whether staff, customers and other stakeholders are informed about how AI-driven decisions are made and whether those decisions can be challenged.
- **Alternative mitigations:** Human oversight of AI recommendations, informed consent mechanisms for customer data use, and retraining or upskilling programmes for staff whose roles may change.
- **Equity considerations:** Whether the benefits of AI deployment are distributed equitably across the organisation or concentrated among shareholders and senior management.
- **Regulatory context:** Legal frameworks governing the use of customer data in automated decision-making systems.
- **Conclusion:** A balanced conclusion that weighs operational benefits against ethical obligations to staff and customers, acknowledging that deployment may be appropriate if adequate safeguards are in place.

| Marks | Level descriptor |
| :--- | :--- |
| No marks | No knowledge or understanding of the relevant issues and concepts. |
| Basic 1–2 marks | Limited knowledge and understanding of the issue. The answer may be little more than a list of points. (General) |
| Adequate 3–4 marks | Detailed knowledge that links the issue to the scenario; fairly balanced analysis. (In context) |
| Competent 5 marks | An appropriate conclusion, linked to the analysis. |
{{< /expand >}}

</div>

---

**Customer segmentation is the process of dividing a customer base into distinct groups based on shared characteristics, such as demographics, location, or purchasing behaviour.**

<div style="margin-left: 40px">

(a) State one benefit to the company of segmenting its customers into groups. **[1]**

{{< expand "Answer" >}}
Award [1 max]:
- Allows more effective, targeted marketing to each group.
- Enables products or services to be tailored to each group's specific needs.
- Helps identify high-value customer groups so resources can be prioritized.
- Improves customer retention by addressing group-specific needs more precisely.
- Supports differentiated pricing or service levels for different customer groups.
- Improves efficiency of marketing spend by avoiding a one-size-fits-all approach.
{{< /expand >}}

(b) Outline one reason dimensionality reduction is important when preparing data for a machine learning model. **[2]**

{{< expand "Answer" >}}
Award [2 max]. Award [1] for identifying a reason. Award [1] for expansion:
- High-dimensional data can make distance metrics less reliable; reducing dimensionality can make it easier to distinguish meaningful groups in the data.
- High dimensionality increases computational complexity; reducing dimensionality can speed up processing and reduce memory usage.
- High-dimensional data can become sparse; reducing the number of dimensions can make patterns easier for the model to detect.
- High dimensionality can increase the risk of overfitting to irrelevant or noisy features; reducing dimensionality can help the model focus on more meaningful information.
{{< /expand >}}

(c) Describe how learning techniques using the association rule could be used to uncover relationships between products purchased by the company's customers. **[3]**

{{< expand "Answer" >}}
Award [3 max]. Award [1] per point:
- Association rule mining analyzes transaction data to identify patterns where certain products are frequently purchased together.
- These relationships can be expressed as rules (e.g. "customers who buy product A also tend to buy product B"), based on how often the combination occurs across all transactions.
- The company can use these rules to inform decisions such as product placement, bundling, or targeted recommendations, similar to how retailers use basket-analysis findings.
{{< /expand >}}

(d) Justify why an unsupervised clustering approach is more suitable than supervised classification for customer segmentation. **[4]**

{{< expand "Answer" >}}
Award [4 max]. Award [1] for identifying a reason why unsupervised clustering is more suitable. Award [1] for expanding on that reason in the context of the small business's customer data. Award [1] for identifying a relevant limitation of supervised classification or further advantage of clustering. Award [1] for a justified conclusion linking the choice of approach to the nature of the problem:
- Customer segments/categories are not known in advance/no pre-labelled customer category data exists; unsupervised clustering discovers natural groupings in purchase data without requiring predefined labels.
- Supervised classification requires a labelled training dataset with examples of each customer class; the small business has no existing labelled dataset with which to train a classifier.

**Alternative answer 1:**
- The goal is to discover unknown or previously unidentified patterns in customer purchasing behaviour; clustering groups customers by similarity in their features, revealing natural customer segments.
- Supervised classification requires predefined classes and labelled training examples; therefore it is less suitable when the business does not already know what customer groups exist.

**Alternative answer 2:**
- Labelling customer purchase data for a supervised classifier requires significant manual effort and domain expertise; unsupervised clustering requires no labelled training data, making it more practical for a small business.
- Supervised classification performance depends on the quality and quantity of labelled examples; which a small business is unlikely to be able to provide in sufficient volume.
{{< /expand >}}

A business plans to use customer clusters generated by a machine learning model to automatically assign customers to different service levels.

(e) Discuss whether the business should implement this plan. **[5]**

{{< expand "Answer" >}}
Award [5 max]. The following points might be considered:
- **Quality of the clustering model:** If the model incorrectly segments a customer, automated decisions may unfairly restrict or downgrade their service level without justification.
- **Transparency:** Customers may not be informed that automated decisions about their service level are being made, raising concerns about accountability and the right to explanation.
- **Bias and fairness:** Clustering may inadvertently group customers by characteristics correlated with protected attributes, for example geographic location or spending capacity, leading to discriminatory service outcomes.
- **Data privacy:** Using customer purchase data to automate service decisions may exceed the original purpose for which data was collected, potentially breaching data protection legislation such as GDPR.
- **Lack of human oversight:** Fully automated decisions remove the opportunity for human review or appeal, which may be ethically or legally required.
- **Business efficiency:** Automated decisions can reduce manual workload, enable personalisation at scale and allow faster more consistent service responses across large customer volumes.
- **Customer trust:** If customers discover that their service level is determined by an algorithm, this may damage trust in the business and harm its reputation.
- **Accountability:** Responsibility for incorrect or harmful automated decisions may be unclear, creating ethical and legal risk for the business.
- **Continuous reassessment:** As the clustering model evolves or underlying customer data shifts, ethical guidelines should be regularly reviewed to ensure ongoing fairness and regulatory compliance.
- **Hybrid approach:** A system in which clustering informs but does not automatically determine service outcomes may balance operational efficiency with ethical safeguards.
- **Nature of clustering:** Unsupervised clustering produces unlabelled groups with no guaranteed correlation to fair service tiers, making direct automation ethically questionable without human interpretation.

| Marks | Level descriptor |
| :--- | :--- |
| No marks | No knowledge or understanding of the relevant issues and concepts. |
| Basic 1–2 marks | Limited knowledge and understanding of the issue. The answer may be little more than a list of points. (General) |
| Adequate 3–4 marks | Detailed knowledge that links the issue to the scenario; fairly balanced analysis. (In context) |
| Competent 5 marks | An appropriate conclusion, linked to the analysis. |
{{< /expand >}}

</div>

---

**A hospital uses a supervised learning algorithm for diagnosis.**

<div style="margin-left: 40px">

(a) Identify two factors that might determine the need for an increase in processing power for this supervised learning algorithm. **[2]**

{{< expand "Answer" >}}
Award [2 max]. Award [1] per point:
- Dataset size/data volume/number of features.
- Algorithm/model complexity.
- Feature engineering.
- Hyperparameter tuning.
- Real-time requirements.
- Ensemble methods.
{{< /expand >}}

An article about algorithmic bias in machine learning appeared in a national newspaper. Some of the hospital’s patients became concerned about the ethics of using supervised learning for diagnosis.

(b) Outline one strategy the hospital could use to address patients’ concerns. **[2]**

{{< expand "Answer" >}}
Award [2 max]. Award [1] per point, from any section:

**Audit:**
- Carry out independent audits to check for algorithmic bias.

**Validate:**
- Run validations to ensure that the algorithm is not biased.
- Cross-reference diagnosis with human diagnosis.

**Public disclosure:**
- Inform patients about the algorithm and its limitations.
- Provide informed consent forms for patients to sign.

**Committee:**
- Set up an oversight committee to approve the use of machine learning.
- Any significant change to algorithms or datasets requires committee approval.
- Have a patient representative on the committee.
{{< /expand >}}

</div>

---

**A hospital uses a deep learning convolutional neural network (CNN) to analyse chest X-rays and predict the likelihood of a patient developing pneumonia.**

<div style="margin-left: 40px">

(a) State one of the layers in a convolutional neural network (CNN). **[1]**

{{< expand "Answer" >}}
Award [1 max]:
- Input layer.
- Output layer.
- Convolution layer/conv layer.
- Pooling layer/subsampling layer/down-sampling layer.
- Fully-connected layer/FC layer.
- Normalization layer.
- Activation layer.
{{< /expand >}}

(b) Identify one reason data cleaning is carried out before training a convolutional neural network (CNN). **[1]**

{{< expand "Answer" >}}
Award [1 max]:
- To improve model accuracy/ensure the model is not trained on poor quality data.
- To ensure inaccuracies/errors/inconsistencies in the data don't lead to false assumptions.
- To remove duplicate data/irrelevant data points.
- Reduce the training time/computational resources required.
- To handle missing values by using imputation (e.g. inserting mean) or removing.
- Ensures the CNN doesn’t make predictions on incomplete data/have gaps in its knowledge.
- To provide uniformity of data/ensure all images are the same size and format.
- To ensure the model isn't giving undue importance to some features over others.
- To balance the dataset (undersampling or oversampling).
- To ensure the dataset doesn’t have an uneven distribution of classes/become biased towards the majority class.
- To avoid overfitting.
- To remove outliers or extreme values in the training data that can cause overfitting.
{{< /expand >}}

(c) Outline one reason a graphics processing unit (GPU) is recommended when training a deep learning convolutional neural network (CNN) model using a large dataset. **[2]**

{{< expand "Answer" >}}
Award [2 max]. Award [1] per point from one section:
- Deep learning involves many matrix operations (multiplications and convolutions); GPUs have many smaller cores designed explicitly for parallel operations.
- Large datasets increase the computational demand; training on a CPU only would be too time-consuming/GPUs speed up the training time.
- Converges by minimizing the cost function (e.g., batch gradient descent) lending itself to simultaneous operations; GPUs provide parallel processing, leading to faster convergence.

Accept any reasonable machine learning process that requires parallelization.
{{< /expand >}}

(d) Describe how the deep learning convolutional neural network (CNN) model could be evaluated using an F1 score. **[3]**

{{< expand "Answer" >}}
Award [3 max]. Award [1] per point:
- Calculate the F1 score as the harmonic mean of precision and recall.
- A low F1 score implies inadequate performance of the CNN model.
- This may require training adjustments or data rebalancing.
- It is an iterative process of adjusting and testing to improve the F1 score.

**Alternative answer:**
- Produce a confusion matrix (TP, TN, FP, FN).
- Calculate precision using $\text{TP} / (\text{TP} + \text{FP})$.
- Calculate recall/sensitivity using $\text{TP} / (\text{TP} + \text{FN})$.
- Calculate $\text{F1 score} = 2 \times (\text{Precision} \times \text{Recall}) / (\text{Precision} + \text{Recall})$.

*Note:*
- *TP is true positive (correctly identified cases of pneumonia).*
- *TN is true negative (correctly identified cases without pneumonia).*
- *FP is false positive (wrongly identified cases of having pneumonia).*
- *FN is false negative (cases of pneumonia that were not identified).*
{{< /expand >}}

The hospital purchased a self-learning robotic cleaner that uses reinforcement learning (RL).

(e) Justify why a robotic cleaner would use reinforcement learning (RL) instead of supervised learning (SL). **[3]**

{{< expand "Answer" >}}
Award [3 max]. Award [1] for identifying an issue. Award [1] for expanding on the issue/stating the context. Award [1] for further evidence highlighting the choice of RL over SL:
- RL works well in dynamic environments where layouts change/hospitals are dynamic environments (beds move, machinery is moved).
- RL involves the cleaner (agent) interacting with the environment (hospital), receiving continuous feedback based on its actions (movement decisions).
- RL allows the robot cleaner to update its learned policy through rewards and punishments.
- SL is trained in advance on a static dataset so would struggle to adapt to untrained layouts/changing environments.
- SL requires accurate labelled datasets, which is impractical for every possible situation or condition in a hospital.

**Alternative answer 1:**
- RL allows for real-time autonomous learning (without interventions).
- The robot (agent) uses RL to interact with the environment making decisions.
- The feedback loop in RL (perform action, get reward, update policy) ensures the robot continuously improves its strategy based on real-time outcomes.
- SL is trained before use and does not learn in real-time.
- Changes in the environment would require external intervention (retraining).
- A dataset with all possible layouts and actions is implausible.

**Alternative answer 2:**
- RL is goal driven/has an ultimate goal of cleanliness.
- RL is designed to allow the cleaner to discover an optimal sequence of actions using trial-and-error.
- RL, unlike SL, can handle the situation where there are delayed rewards.
- SL is not designed to find the best sequence of actions.
- SL is designed to predict outcomes based on provided input.
- SL is suited to classification and regression tasks, not optimization tasks.
{{< /expand >}}

A deep learning algorithm was implemented to automatically monitor the hospital’s social media sites. The model uses natural language processing to classify comments into categories like “compliments” and “complaints”.

Members of the public are asked to remove any comments that are not supported by evidence. However, the hospital’s CEO is concerned about the ethical issues of doing this, as it may be considered online harassment.

(f) Discuss whether the hospital should ask members of the public to retract their comments. **[5]**

{{< expand "Answer" >}}
Award [5 max]. The following points might be considered:
- Definition of online harassment — any form of bullying or intimidation that takes place through digital mediums.
- Consideration of the context because much depends on the comments.
- The sensitivity shown by hospital staff — only online harassment when they harm, threaten, or are offensive. They may only be asking for retractions in extreme circumstances.
- The method of contacting public members (online, email, phone).
- How the hospital obtained members' contact details (right to privacy).
- Freedom of speech and protection from unsubstantiated comments.
- Potential impact on the public's trust in the hospital.
- Alternative suggestions to the current practice to alleviate ethical concerns.
- Legal implications such as GDPR.
- Impacts of online harassment can be severe, leading to emotional distress, anxiety, depression, and even self-harm or suicide in extreme cases.
- Is it ethical to use machine learning in this situation.
- Consideration of the training data used for sentiment analysis.
- The accuracy and potential bias (e.g. ethnicity, socio-economic status, gender) of the model.

| Marks | Level descriptor |
| :--- | :--- |
| No marks | No knowledge or understanding of the relevant issues and concepts. |
| Basic 1–2 marks | Limited knowledge and understanding of harassment. The answer may be little more than a list of points. (General) |
| Adequate 3–4 marks | Detailed knowledge that **links** harassment to the scenario; Fairly balanced analysis. (In context) |
| Competent 5 marks | An appropriate conclusion, linked to the analysis. |
{{< /expand >}}

</div>

---

**A company has implemented a multidimensional database model, which is beneficial for data mining.**

<div style="margin-left: 40px">

(a) List three benefits of using a multidimensional database model for data mining. **[3]**

{{< expand "Answer" >}}
Award [3 max]. Award [1] per point:
- Data cubes allow for fast retrieval of data (across various dimensions).
- Allows for multi-dimensional analysis.
- Optimised for aggregation/calculations across multiple dimensions.
- Supports complex queries that can drill down, roll up, slice, and dice through the data.
- Facilitating the discovery of patterns and insights in large datasets.
- Designed for high performance in analytical querying.
- Uses Online Analytical Processing (OLAP) tools (for sophisticated analysis and visualisation).
- Supports rapid summarisation and aggregation.
{{< /expand >}}

The extract, transform, load (ETL) process was used to extract data from a database, transform it and load it into a data warehouse.

(b) Define the term data warehouse. **[1]**

{{< expand "Answer" >}}
Award [1 max]:
- A centralised repository that integrates data from various sources.
- It is a subject-oriented data store.
- Data store designed for decision-making.
- Large store of historical and current data for trend analysis.
{{< /expand >}}

(c) Explain the need for data transforming in the ETL process. **[5]**

{{< expand "Answer" >}}
Award [5 max]. Award [1] per point up to [4] max. Award [1] for reasoned argument:
- Data from different sources may have different formats; so the data needs to be transformed into a consistent structure to match the schema of the data warehouse / standardize data.
- Transformation is needed to clean the data (by removing errors, duplicates, missing and invalid values); to improve the quality of the data.
- It can aggregate/summarise data (e.g., calculating totals) from individual transactions; to make the data more useful for analysis and reporting.
- Transformation removes or reformats irrelevant fields; to optimise the data for storage and performance.
- To ensure data integrity/consistency when data is loaded into the data warehouse.
- Ensures that the loaded data is ready for business intelligence tools/querying/reporting.

*Note: Accept an example of transformation: Dates may appear as DD/MM/YYYY in one database and MM-DD-YYYY in another, so they must be converted to a single consistent format.*
{{< /expand >}}

Common programming errors are input into a decision tree to predict possible programming errors.

(d) Describe how predictive modelling using decision trees can help predict programming errors. **[4]**

{{< expand "Answer" >}}
Award [4 max]. Award [1] per point:
- The system uses old code where the errors are already known.
- It looks for features in the code that may cause errors, such as long code, many loops, missing validation or complex conditions.
- A decision tree is trained using these examples.
- The decision tree splits the code into branches based on these features.
- Each branch leads to a prediction, such as “likely to contain an error” or “unlikely to contain an error”.
- New code can be passed through the decision tree to predict whether it may contain errors.
- The prediction can help programmers check risky parts of the code first.
- The decision tree can be improved when more examples of errors are added.
{{< /expand >}}

The company wants to ensure copyrighted code is not used in its projects. Deviation detection is applied to a historical dataset of code to establish baseline patterns.

(e) Describe how deviation detection could be used to identify copyrighted code. **[2]**

{{< expand "Answer" >}}
Award [2 max]. Award [1] per point:
- Historical dataset of legitimate code is fed into a machine learning/statistical model.
- Baseline pattern/deviation thresholds are established.
- New code is continuously input to the model created/trained.
- Codes that deviate from the baseline are flagged as copyrighted.
- Causes of deviation might include different naming conventions, unusual structure/logic, change in complexity, etc.

*Note: Any reasonable statistical model or ML model should be awarded a mark.*
{{< /expand >}}

The company uses cluster analysis and classification to gain insights into coding practices and identify areas for improvement.

(f) Compare cluster analysis and classification techniques in this scenario. **[5]**

{{< expand "Answer" >}}
Award [5 max]:
- Award [1] for each comparison between cluster analysis and classification [2] max.
- Award [1] for showing understanding of cluster analysis (e.g., definition).
- Award [1] for showing understanding of classification (e.g., definition).
- Award [1] for programming comparison using both cluster analysis and classification.

**Definitions:**
- Cluster analysis is an unsupervised machine learning technique used to discover groups of items in a large dataset based on the similarity of the items in the dataset.
- Classification is a supervised machine learning technique used to place data items into predefined categories/classes based on their features.

**Similarities:**
- Both are data mining / machine learning techniques used to analyse coding-practice data.
- Both use features/attributes of code, such as commenting, modularity, complexity, error handling or conciseness.
- Both can identify patterns/trends in coding practices.
- Both can be used to support decision-making, for example identifying areas where programmers need improvement.
- Both can group or organise data in some way, although classification uses predefined groups and clustering discovers natural groups.
- Both can be used to improve programming quality, for example by highlighting weak coding habits.

**Programming example:**
- Cluster analysis might group based on unexpected features, whereas classification would look at labels such as commenting, error handling, modularity, conciseness.

*Note: The programming comparison can relate to either differences or similarities.*
{{< /expand >}}

</div>

---

**A genetic algorithm will be used to develop a self-driving car’s antenna to communicate with traffic lights and other vehicles.**

<div style="margin-left: 40px">

(a) Describe the steps a genetic algorithm would use to develop an antenna for a self-driving car. **[3]**

{{< expand "Answer" >}}
Award [3 max]:
- Create the initial population of antenna designs.
- Evaluate fitness of each design/test each design against the goal.
- Apply selection/crossover/mutation.
- Iterate against a stopping condition/approaching convergence.

*Note: Accept: Establish the goal for the antenna design (e.g. maximising signal range, minimising interference, optimising bandwidth).*
{{< /expand >}}

Some aspects of self-driving cars are designed using neural networks.

(b) Sketch a simple block diagram, with labels, of a neural network. **[2]**

{{< expand "Answer" >}}
Award [2 max]:
- Award [1] for min. 2 inputs / 3 hidden / 2 output nodes.
- Award [1] for uni-directional arrows.

*(Note: Diagram in source shows an Input layer of 3 nodes connected via directional arrows to a Hidden layer of 4 nodes, which connects via directional arrows to an Output layer of 2 nodes.)*
{{< /expand >}}

Self-driving cars use computer vision to identify objects.

(c) Outline two differences in the way supervised and unsupervised learning are used to identify objects. **[4]**

{{< expand "Answer" >}}
Award [4 max]. Award [1] for each point (Mark [2] + [2]):
- **Training:** Supervised learning (SL) trains on a labelled dataset; Unsupervised learning (UL) trains without labelled outputs.
- **Approach:** SL datasets learn to classify objects from the labels; UL clusters similar objects together/detects anomalies in visual data.
- **Environment:** SL works well when objects are well known and defined in advance; UL is advantageous in scenarios where the types of objects or patterns to be identified are not pre-defined.
{{< /expand >}}

Self-driving cars communicate to their passengers using natural language processing and voice recognition.

For example, a passenger could say, “Take me home via the scenic route,” and the natural language processing should correctly interpret this instruction.

(d.i) Identify a noun in this instruction. **[1]**

{{< expand "Answer" >}}
Award [1 max]. Award [1] for either answer:
- Route.
- Home.
{{< /expand >}}

(d.ii) Explain the semantics of this instruction. **[4]**

{{< expand "Answer" >}}
Award [4 max]. Award [1] for point:
- Semantics is used to identify the intent of the speaker.
- Based on contextual understanding.
- Example: awareness that ‘home’ is the place of residence.
- Uses cultural or situational awareness to grasp the meaning.
- The passenger wants a slight detour through a picturesque route.
{{< /expand >}}

The passenger could also use natural language to check the grammar of messages sent from the self-driving car. The model would suggest and include missing words.

For example, “I late. Don’t wait me,” might be interpreted as, “I am late. Don’t wait for me.”

(e) Compare voice recognition with natural language grammar checking using neural network modelling. **[6]**

{{< expand "Answer" >}}
Award [6 max]. Award [2] for each comparison:
- **Architectural complexity:** Voice recognition uses a combination of NN types (e.g. CNN for audio extraction, RNNs/LSTMs/transformer for speech sequencing); whereas grammar checking uses advanced NLP/Transformers.
- **Data processing:** Voice recognition uses audio data / Voice requires audio to text conversion; whereas grammar checking uses text data.
- **Preprocessing:** Voice recognition uses preprocessing for noise reduction and normalization of audio signals; whereas text includes tokenization, part-of-speech tagging, and parsing for syntactic analysis.
- **Training data:** Voice recognition requires diverse datasets (accent, background noises) of spoken language; whereas grammar checking requires large text corpora, with grammatically correct and incorrect sentences.
- **Feature extraction:** Voice recognition converts sound waves into spectrograms or MFCCs; whereas grammar checking converts words into vectors.
- **Sequential processing:** Both tasks rely heavily on sequential data processing; both detect anomalies in sequence patterns.
- **Real-time processing:** Voice recognition requires real-time whereas grammar checking is less time-sensitive; both update the models based on user interactions / both use continuous learning mechanisms.
- **Post-processing:** Post-processing with voice recognition includes language modeling to improve word choice and fluency; whereas grammar checking involves not just identifying errors but also suggesting corrections.
- **Computational resources:** Both are resource intensive; voice recognition requires significant computational resources for real-time processing of audio data; whereas grammar checking focuses on linguistic analysis.
- **Types of errors:** Errors in voice recognition stem from misinterpretation of sounds or speech nuances; in grammar checking, errors are related to the misuse of language rules.
{{< /expand >}}

</div>

---

**Genetic algorithms are based on Darwin’s theory of natural selection. The process selects the fittest individuals.**

<div style="margin-left: 40px">

(a) Identify three of the phases in a genetic algorithm. **[3]**

{{< expand "Answer" >}}
Award [3 max]:
- Establish initial population.
- Define the fitness function.
- Selection.
- Crossover.
- Mutation.
- Evaluation.
- Replacement.
- Reproduction.

Accept other valid answers.
{{< /expand >}}

Developments in machine learning and neural networks have led to simulations that are able to beat the leading human players of games. For example, Deep Blue beat Gary Kasparov in chess, and Alpha Go beat Fan Hui in go (a Chinese strategy board game).

The neural network used to defeat Fan Hui used the go board (see Figure 6) as an input device.

**Figure 6: The go board**
*(Image of a Go board with black and white stones)*

Within the neural network there is a policy layer that selects the next move. There is also a value network that predicts the winner of the game.

(b) State two components of a neural network. **[2]**

{{< expand "Answer" >}}
Award [2 max]:
- Input layer.
- (One or more) hidden layers.
- Output layer.
{{< /expand >}}

(c) Identify the steps that could be used to train the neural network used for the simulation of go to recognize patterns of play. **[5]**

{{< expand "Answer" >}}
Award [5 max]:
- Teach the rules for moves allowed in the game.
- Teach typical moves based on previous moves.
- Allow the neural network to predict moves (based on previous moves).
- Learn from the results.
- Play against human players (of differing abilities).
- Play against itself.
- Use feedback loops to modify its decision making.
- Link back to the value network to judge how successful it has been.

Accept other valid answers.
{{< /expand >}}

(d) Explain how supervised learning and unsupervised learning could lead to different outputs from the neural network. **[5]**

{{< expand "Answer" >}}
Mark as [2] + [2] + [1]:

**Award [2 max] for statements about supervised learning:**
- Supervised learning uses labelled data.
- To teach known outcomes based on given inputs.
- Which can make the results more predictable.

**Award [2 max] for statements about unsupervised learning:**
- Unsupervised learning uses unlabelled data.
- The AI learns by looking for patterns and relationships (on its own/with minimal human input).
- Unsupervised learning can lead to unpredictable outcomes.

**Award [1 max] for a concluding statement:**
- Unsupervised learning is more random with potentially deeper learning than supervised learning.
- Learning Go may benefit more from unsupervised learning because it may lead to more interesting gameplay.
{{< /expand >}}

Neural networks can be used in a variety of contexts, such as for predicting outcomes of board games like go and chess or for natural language processing.

(e) Explain how advances in natural language processing have improved the accuracy of the predictions of neural networks. **[5]**

{{< expand "Answer" >}}
Award [5 max] overall. Award [3 max] from any cluster:

**Pre-trained Language Models/Transferred Learning:**
- Are pre-trained on large data sets.
- And can be fine-tuned for specific tasks.
- With a smaller set of labelled data.

**Transformer Architecture:**
- Use self-attention mechanisms.
- To effectively model long-range dependencies in text.
- Processing sequences in parallel.
- Allowing faster and more accurate training on large data sets.

**Contextual Embedding:**
- Words are represented with a context (for example, school-building vs school-fish).
- Which greatly enhances semantic understanding/reduces ambiguity.

**Larger/More diverse data sets for training:**
- Reduce bias.
- Increase robustness.
- Enhance understanding of nuances/idiom.
{{< /expand >}}

</div>

---

**A team of scientists plan to travel to 54 capital cities in Africa to gather population data. They plan to use a genetic algorithm to determine the shortest route between the 54 cities.**

**A random set of solutions is placed into a mating pool.**

<div style="margin-left: 40px">

(a.i) State what data is stored in each solution. **[1]**

{{< expand "Answer" >}}
Award [1 max]:
- An array/list/chromosome.
- 54 countries/city names.
{{< /expand >}}

(a.ii) Outline why the set of solutions are random. **[2]**

{{< expand "Answer" >}}
Award [2 max]:
- Randomness adds population diversity.
- To ensure that a (near) optimal solution is found/avoid local extrema.
{{< /expand >}}

The mating pool is a component of a genetic algorithm.

(b) Identify two other components of a genetic algorithm. **[2]**

{{< expand "Answer" >}}
Award [2 max]:
- Selection method.
- Crossover method.
- Mutation rate.
- Elitism.
- Fitness function.
{{< /expand >}}

The scientists come across people who do not know their age. They decide to use a supervised machine learning model to estimate the age of these people from photographs.

(c) Describe the steps to create a supervised machine learning model to estimate ages from photographs. **[5]**

{{< expand "Answer" >}}
Award [5 max]:
- Photographs of people with known ages are collected / Gather a data set with labels (known age).
- The dataset is split into training, (validation), and test data.
- The machine learning model is trained with the training data.
- The test data is used to determine accuracy.
- Errors in results are used to improve accuracy. (Accept: The process is repeated).
- The model is then run on the unknown photographs.
{{< /expand >}}

The scientists plan to develop a natural language processing (NLP) application as a translation tool.

(d) Explain the differences between the cognitive and heuristic approaches to machine language learning. **[4]**

{{< expand "Answer" >}}
Award [4 max]:
- Cognitive models are based on human cognition/learning processes; whereas heuristics use algorithms to learn from large datasets (data-driven).
- Cognitive models learn using rules and logic to mirror human language learning; whereas heuristics learn through pattern recognition and optimization (trial-and-error).
- Cognitive models generate language in a human-like way (i.e. syntax, grammar and semantics); whereas heuristics do not 'understand' language like humans (more abstract).
- Cognitive models struggle with language nuances; whereas heuristic models can sometimes outperform cognitive models in tasks such as language translation.
- Cognitive models demonstrate reasoning behind decisions that can be understood; whereas heuristic models act as "black boxes," making it hard to interpret.
- Cognitive models may provide an optimal solution; whereas heuristics may provide a near optimal solution.
- Cognitive models can be complex due to their attempt to replicate the intricacies of human cognition, whereas heuristic models are simpler.
- Cognitive models require less data/computational resources than heuristic models.
{{< /expand >}}

An unsupervised learning approach is being considered to develop an NLP application.

(e) Evaluate the suitability of unsupervised learning in developing an NLP application. **[6]**

{{< expand "Answer" >}}
Award [6 max]:
- UL reveals language patterns that humans might easily miss / bridges the causal gap between input and output observations / does not have human bias.
- It explores raw data with an unknown structure.
- UL requires a large quantity of language data.
- There may not be enough data (for some African languages) for the algorithm to work.
- Does not require datasets of labelled data.
- Which human experts have to identify, categorize, and annotate (saves time / expense).
- Difficult to measure accuracy or effectiveness.
- Output is unknown so results may be difficult to interpret / Need to be tested with humans.
- Possible to learn larger and more complex models (e.g. the connection between two sets of observations).
{{< /expand >}}

</div>

---

**Books are sold in physical bookshops and by online retailers. Each retailer maintains a unique database of books sold.**

**Online retailers can have a much greater range of books available. Books that are very rarely sold are not stocked and can be printed on demand.**

**Information from each retailer’s database is loaded into a data warehouse where data analytics take place.**

<div style="margin-left: 40px">

(a) Outline one advantage of using a data warehouse. **[2]**

{{< expand "Answer" >}}
Award [2 max]. Note: Award any two from one group only:

- **Enhance business intelligence:** Since they integrate huge amounts of data from different sources; managers and executives can make more informed decisions based on diverse data.
- **Reduce decision-making time / Timely access to data:** Users can quickly access critical data all in one place / they won’t waste time to access data from multiple sources; executives can query data/generate reports themselves without waiting for technical support.
- **Enhances data quality and consistency:** Data transformation / standardisation / cleansing is enforced; ensuring data accuracy and consistency across different sources / eliminating inconsistencies in data from different sources.
- **Provides historical intelligence:** They store large amounts of historical data that allow analysis of different time periods and trends; in order to make future predictions.
- **Provides more efficient access to data / Improves query processing time:** As data is optimised for reporting (rather than transaction processing); through de-normalization / removal of constraints.
{{< /expand >}}

(b) Explain why the data from the individual retailers is transformed before it is loaded into a data warehouse. **[3]**

{{< expand "Answer" >}}
Award [3 max]:
- When the data is collected from different book retailers, each will have their own formats or standards.
- Data must be standardized to conform with the structure of the data warehouse.
- The data is transformed to select the data that is useful for analysis.
- The data is optimised for retrieval.
- Aggregation of data / summarizing and consolidating large sets of detailed data into a more concise and manageable data set; improves query performances and reduces storage requirements.
- Allow an example related to the scenario (book sales) such as splitting dates into day, month, year for book sales records.
{{< /expand >}}

(c) Explain why data warehouses use timestamping. **[3]**

{{< expand "Answer" >}}
Award [3 max]:
- Data warehouse update happens in real time / Data in a data warehouse is time dependent / Data is only valid for a period.
- The user’s needs (data required) change with time.
- A record update on a transaction is unique with the timestamp.
- Since a data warehouse contains both current and historical data; timestamps are required to compare data from different times / helps to know the last update of a record.
- The Retention Limitation Obligation prohibits organisations from holding personal data indefinitely if there are no legal or business justifications for doing so; therefore, timestamping can be used as a tool to help ensure data is current.
{{< /expand >}}

Predictive modelling uses decision trees and neural networks.

(d) Distinguish between decision trees and neural network learning algorithms. **[2]**

{{< expand "Answer" >}}
Award [2 max]. Award one mark for decision tree and one mark for neural network learning algorithms. Do not give both marks for giving the opposite answer to one already given:

**Decision trees:**
- Construction of decision tree classifiers does not require any domain knowledge or parameter setting, and therefore appropriate for exploratory knowledge discovery.
- May struggle to capture complex, non-linear relationships between features.
- Generally easy to assimilate/understand by humans / Easy to understand the logic behind the decision-making process.
- The learning and classification steps of decision tree induction are simple and fast.
- Decision tree classifiers have good accuracy with smaller sets of structured/tabular data.
- Decision tree induction algorithms have been used for classification.
- Uses estimates and probabilities to calculate likely outcomes.

**Neural Networks learning algorithms:**
- Needs domain knowledge and parameter setting.
- More complex to assimilate/understand by humans.
- Superior for tasks involving complex patterns and high-dimensional data (e.g., image and speech recognition).
- High tolerance of noisy data as well as their ability to classify patterns on which they have not been trained.
- Requires significant computational resources and time.
- Potential for high accuracy with large datasets.
- Uses activation functions and link weights to calculate the next output value.
{{< /expand >}}

Different data mining techniques are used to discover patterns.

(e) Outline why deviation detection is used in data analytics. **[4]**

{{< expand "Answer" >}}
Award [4 max]. Note: Max 3 if no link to the scenario is seen:
- To provide a statistical technique/method; to direct appropriate marketing to certain types of books; which helps to detect outlying data that does not fit the assumed model.
- For example, to detect books with abnormally high or low sales.
- It can be used to predict the trends and patterns of demand for certain books/genres in the future.
- It can help discover new opportunities for product development and marketing strategies.
- As anomalies can sometimes reveal hidden patterns or trends that weren't previously known.
- For example, very high book sales in a particular month can reveal a new market niche for that book, informing increasing stock to meet demand for the period.
- Detecting anomalies can point to the presence of errors or fraud in transactions.
- Further investigation can be done to fix the error or detect/prevent the fraud.
{{< /expand >}}

(f) Compare cluster analysis and forecasting as techniques to understand and predict data in data mining. **[6]**

{{< expand "Answer" >}}
Award [6 max]. Mark as [3] and [3]:

**Cluster analysis:**
- Employs unsupervised learning strategy / there are no pre-existing data labels.
- To discover groups/clusters of data points based on some similarities/differences within the data.
- The main focus is to find hidden patterns in the data points and segment them for further analysis.
- It is applied in anomaly detection, target marketing, fraud detection analysis, market segmentation etc. (accept one example relating to the scenario).

**Forecasting:**
- Is a supervised learning strategy / usually uses historical data with labelled target variables.
- To predict (future) values based on historical data / To predict the value of a dependent variable based on the value(s) of independent variable(s).
- The main focus is predicting (future) trends or events.
- It is applied in call volume prediction, weather forecasting, demand forecasting, stock market prediction etc. (accept one example relating to the scenario).
{{< /expand >}}

</div>

---

**Artificial neural networks are designed to mimic the functioning of biological networks.**

<div style="margin-left: 40px">

(a) Draw a block diagram to represent the interaction between the different parts of an artificial neural network. **[2]**

{{< expand "Answer" >}}
Award [2 max]:
- Award [1] for diagram with 3 connected areas.
- Award [1] for correct labelling.

*(Note: Diagram in source shows 4 nodes in the "Input layer" fully connected to 5 nodes in "One or more hidden layers", which are fully connected to 2 nodes in the "Output layer".)*
{{< /expand >}}

A number of applications involving artificial neural networks are related to communication. This includes: speech recognition, optical character recognition and natural language processing.

(b) Explain how speech recognition and natural language processing are used to facilitate communication. **[4]**

{{< expand "Answer" >}}
Award [4 max]:
- Speech recognition requires the input of an acoustic signal.
- Input to speech recognition systems must be precise (with specific named requirements).
- The neural network tries to identify the words that were spoken using deep learning.
- The output is then given based on probability, where the system will offer the highest probability ‘suggestion’ as the required output.
- Natural language processing is the ability of the computer system to understand the human language.
- Natural language processing is designed to understand the input from a user as though they were interacting with another person.
- This system would take the data from the speech recognition as its input and attempt to work out what is required.

Accept other valid statements. *Note: accents or speech impediments are not related to the structure of language.*
{{< /expand >}}

Some hotels are starting to use robots. Robots are used as receptionists to welcome and register guests. Others take verbal orders for drinks and make them.

(c) Outline two key structures of natural language that may make it difficult for robots to understand what the hotel guests are saying. **[4]**

{{< expand "Answer" >}}
Award [4 max]. Award [1] for name of key structure; Award [1] for appropriate expansion and/or example. Mark as [2] and [2]:
- **Syntax:** Spoken natural language often uses sentences that are not semantically complete e.g. “My case please” which means something like “Get me my case please”.
- **Semantics:** Natural language includes many referents that need to be resolved for the robot to be able to obey, e.g. the words in human speech like “My case is over there. Bring *it* to my room”.
- **Pragmatics:** Natural language uses implied understanding, e.g. a person might say “Can you take my case to my room?” to which “Yes, I can” would not be a correct answer as the original statement is pragmatically an instruction but it is semantically a question. *(Note: Pragmatics is not on the syllabus, but it is an acceptable answer.)*
{{< /expand >}}

(d) Outline two developments in the use of modern machine text translators. **[4]**

{{< expand "Answer" >}}
Award [4 max]. Mark as [2] and [2]:
- **Hybrid machine translation:** Makes use of the strengths of statistical and rule-based translation techniques.
- **Neural machine translation:** Makes use of a deep learning-based approach.
{{< /expand >}}

Using machine learning enables the trained robot to work independently. Two examples of machine learning are supervised learning and unsupervised learning.

(e) Compare supervised and unsupervised learning in relation to human–computer interaction through artificial neural networks. **[6]**

{{< expand "Answer" >}}
Award [6 max]:

**Supervised learning:**
- Uses rules to follow to match output to known/given input.
- It makes use of training data to learn the link between the input and output.
- It has access to labels and has prior knowledge of the datasets.
- The training data can be generalized and the resulting model accurately used on new data.

**Unsupervised learning:**
- Does not use output data / has no labelled prior knowledge.
- The algorithm is left to discover and present the hidden structure in the data.
- It is able to use its own prior knowledge/learning to develop further.
- Which allows it to perform more complex tasks over time.
{{< /expand >}}

</div>

---

**Keyboards with a QWERTY layout are not optimized for typing speed when typing in English. A genetic algorithm is a search heuristic that can be used to search for a near-optimal keyboard layout.**

**A group of random keyboard layouts is used for the initial population.**

<div style="margin-left: 40px">

(a.i) Outline one effect of increasing the size of the initial population. **[2]**

{{< expand "Answer" >}}
Award [2 max]:
- Will increase the potential variation in chromosomes/increase diversity; which may increase the time to produce a near-optimal solution.
- Will increase the potential variation in chromosomes/increase diversity; which may help the GA find a near-optimal solution.
{{< /expand >}}

(a.ii) Explain why you might not start with a random population of keyboard layouts. **[3]**

{{< expand "Answer" >}}
Award [3 max]:
- A random population sample may not solve the problem on its own/produce poor results.
- Because there is an exceptionally large number of possible layouts.
- You could start with keyboards that already exist (e.g. DVORAK)/near optimal keyboards/better than random keyboard layouts.
- Optimizing the population will reduce the required number of generations.
- Negate the effects of other factors (e.g. mutation rate, crossover).
{{< /expand >}}

A fitness function value is generated for each keyboard layout.

(b) Explain the role of the fitness function value in genetic algorithm inheritance. **[3]**

{{< expand "Answer" >}}
Award [3 max]:
- The fitness function value is a fitness score given to each individual/keyboard.
- The score represents how closely the individual matches the optimal target.
- The individuals/keyboards with the highest scores will be selected for reproduction.
- In this case, the fitness function is probably generated from expected times between consecutive key presses using a bank of common words/sentences (or some other statement concerning the development of a fitness function).

Accept statements that are not linked to the scenario.
{{< /expand >}}

Single-point crossover is rejected as the crossover method.

(c) Outline one reason why single-point crossover is not suitable for this scenario. **[2]**

{{< expand "Answer" >}}
Award [2 max]:
- If half of a keyboard is taken from each parent; there will be duplication of keys/inherit the letter A from both parents.
{{< /expand >}}

Natural language processing (NLP) research has led to speech recognition being used by numerous applications.

(d) Identify four factors that have led to advancements in speech recognition. **[4]**

{{< expand "Answer" >}}
Award [4 max]:
- Increase in computing power.
- Big data/availability of linguistic data; which can be used to improve testing.
- Advances in machine learning algorithms/artificial intelligence.
- Greater understanding of human language structure/semantics/phonology.
{{< /expand >}}

One of the biggest challenges in NLP is the context-dependent nature of human language.

(e) Explain how language context presents a challenge for NLP machine-learning algorithms. **[4]**

{{< expand "Answer" >}}
Award [4 max]:
- Language depends on a context understood by both parties.
- The context may be unclear/unrelated context may be assumed.
- Emotion, sarcasm for example, may alter the sentence meaning.
- Need to consider phonological/phonemic/morphological/semantic/pragmatic levels.
- Machines can’t interpret context without adequate training/reinforcement learning.
- Large datasets that include context would need to be used for supervised learning.
- Recurrent neural networks that learn from unsupervised training may not be effective.

*For 1 mark accept a generic statement such as: NL is ambiguous. Accept suitable examples.*
{{< /expand >}}

Machine translation is a means of communicating between different languages, such as English to French or Bengali to Polish.

(f) Outline one reason why machine translation is less effective when translating from Bengali to Polish than when translating from English to French. **[2]**

{{< expand "Answer" >}}
Award [2 max]:
- Machine translation is based on learning patterns from large datasets of translated passages; more data is stored in English and French / more translations from English to French have been completed; thus, the AI algorithms have more training data from which to learn.
- The AI is likely to use English as an intermediate for translation from Bengali to Polish; because there are more datasets of Bengali to English and English to Polish than Bengali to Polish; this increases the likelihood of translation errors.
- Bengali and Polish use different alphabets, whereas English and French use very similar alphabets; this increases the likelihood of correct translations/has an impact on the ease of the translation.
{{< /expand >}}

</div>

---

**Autonomous vehicles, or self-driving cars, make use of genetic algorithms.**

<div style="margin-left: 40px">

(a) Outline how a genetic algorithm is iterative. **[2]**

{{< expand "Answer" >}}
Award [2 max]:
- A genetic algorithm begins with an initial population.
- The population in each iteration is called a generation.
- The algorithm loops through generations.
- Each generation is modified as it iterates.
{{< /expand >}}

(b) Outline the role of the fitness function in a genetic algorithm. **[2]**

{{< expand "Answer" >}}
Award [2 max]:
- A fitness function is a type of quantitative function.
- Used to evaluate how close a generation is to the optimum solution.

Other correct statements about fitness function should be credited.
{{< /expand >}}

Autonomous vehicles can be controlled by the “drivers” using verbal commands which can be “learned” by either supervised or unsupervised learning.

(c.i) Outline one benefit of using supervised learning in order for the autonomous vehicle to learn verbal commands. **[2]**

{{< expand "Answer" >}}
Award [2 max]:
- Supervised learning contains a set of possible outcomes for a range of given (labeled) inputs.
- The reaction/response of the autonomous vehicle is more predictable.
{{< /expand >}}

(c.ii) Outline one benefit of using unsupervised learning in order for the autonomous vehicle to learn verbal commands. **[2]**

{{< expand "Answer" >}}
Award [2 max]:
- Unsupervised learning allows for a much wider range of responses to given (unlabeled) inputs.
- So, the autonomous vehicle would be able to react appropriately to unforeseen events/inputs.
- Such as tone/volume of voice may be interpreted to require an urgent reaction/change of direction / Different dialects need to be learnt/understood/responded to.
{{< /expand >}}

(d) Explain the advances in natural language processing that will ensure the autonomous vehicle responds appropriately to verbal commands. **[5]**

{{< expand "Answer" >}}
Award [5 max]:
- (Natural language processing) techniques to extract semantic data and classify content.
- To enable the interface to determine the command being given.
- The process may be able to understand the urgency of the command.
- To allow it to implement appropriate actions in a timely manner.
- E.g. to avoid a collision its sensors haven’t detected that is coming up.

*Note: Award [3 max] for answers that do not specify any advances in NLP.*
{{< /expand >}}

(e) Explain why there are differences between human and machine learning of a language. **[5]**

{{< expand "Answer" >}}
Award [5 max]:

**Human Learning [3 max]:**
- A human learning a new language learns rules of the language.
- And develops further knowledge of the language by applying the rules and gaining experience.
- A human child learning a language for the first time begins by learning the meaning of language as it is addressed to them.
- And gradually develops their understanding of the rules of the language.

**Machine Learning [3 max]:**
- Machine language learning systems work via statistical methods.
- They don’t respond to users by syntactic analysis of the input.
- But by complex ‘matching’ of the input to stored examples and responses.
- Computer translation is not always totally correct in real terms because humans, in the spoken word, do not always apply syntax strictly.

Other correct statements about the difference in learning should be credited.
{{< /expand >}}

(f) Describe the use of a chatbot. **[2]**

{{< expand "Answer" >}}
Award [2 max]:
- The chatbot will simulate a conversation with a human.
- It is used to engage humans in order to answer standard queries or for direct marketing.

Accept the use for entertainment.
{{< /expand >}}

</div>

---

## Paper 2 (Theme B: Computational Thinking and Problem-solving)

### [B2.1 Programming fundamentals]

**Algorithmic Design**

<div style="margin-left: 20px">


Explain why abstraction is required in the design of algorithms.  **\[3\]**

{{< expand "Markscheme" >}}

*Award **\[3 max\]***.
- Abstraction allows us to create a general idea of what the problem is and how to solve it;
- Abstraction removes all specific detail, and any patterns that will not help in solving a problem. This helps in forming a "model" (If designers don't abstract they may end up with the wrong solution to the problem they are trying to solve);
- Abstraction is widely used because there exist a number of "patterns" in programming that keeps repeating in every application/program;
- The pattern corresponding to an issue can be found, then the abstract solution to it can be found and implemented, and the problem is solved;
- Most programming languages provide some built-in abstract patterns, which are easy to use (some API provides more advanced patterns); 
- Abstraction is the process of taking away or removing characteristics from something in order to reduce it to a set of essential characteristics;
- In object-oriented programming, abstraction is one of three central principles (along with encapsulation and inheritance);
- Through the process of abstraction, a programmer hides all but the relevant data about an object in order to reduce complexity and increase efficiency;
- The resulting object itself can be referred to as an abstraction, meaning a named entity made up of selected attributes and behavior specific to a particular usage of the originating entity. 
- Abstraction is related to both encapsulation and data hiding; 
{{< /expand >}}


Outline what is meant by the term "abstraction".  **\[2\]**

{{< expand "Markscheme" >}}

Award **\[2 max\]**
- *one of the key concepts of OOP languages;*
- *to decompose complex problems;*
- *Hide / remove unnecessary details;*
- *look for recurring patterns;*  
<br>

**Example 1 (OOP)**
- Abstraction is a process in which a programmer hides / removes all but the relevant data about an object;
- in order to reduce complexity / increase efficiency; **<br><br>  

**Example 2 (OOP)**
- Abstraction in OOP is a programming methodology in which details of the programming codes are hidden away from the user;
- and only the essential things are displayed to the user; **<br><br>  

**Example 3 (OOP)**
- Abstraction is one of the key concepts of OOP languages;
- its main goal is to handle complexity (by hiding/removing unnecessary details); 

**Example 4**
- Abstraction is the process of ignoring the characteristics of patterns that we don't need;
- in order to concentrate on those that we do need; 

**Example 5**
- Abstraction means decomposing complex problems;
- And then looking for patterns among and within the smaller problems (that make up the complex problem); 
{{< /expand >}}

</div>

---

### [B2.2 Data structures]


**There are 200 students in a school. Their names are held in the one-dimensional string array `STUDENTS`. The one-dimensional integer array `MARKS` stores marks (0--100 inclusive) that students scored in an examination.**

<div style="text-align: center">

***Figure 1: Example data stored in the two arrays** `STUDENTS` **and** `MARKS`*


{{< figure src="images/courses/practice_questions/grades_arrays.png" width="40%">}}

</div>

<div style="margin-left: 20px">


The one-dimensional integer array `GRADES` will be used to store the grades awarded to students based on their examination marks.


In **Figure 1**, Boris Mount scored 88 marks. His grade will be stored in `GRADES[1]`. Consider the following algorithm that the school currently uses for awarding grades:

```python
GRADES[K] = 1 + (MARKS[K] // 10)

if GRADES[K] == 7:
    GRADES[K] = 7
```


(a.i) Determine the value of `GRADES[0]`.  **\[1\]**

{{< expand "Markscheme" >}}

*Award **max** \[1\].*
- 1; 
{{< /expand >}}


(a.ii) Determine the value of `GRADES[1]`.  **\[1\]**

{{< expand "Markscheme" >}}

*Award **max** \[1\].*
- 7; 
{{< /expand >}}


(a.iii) Determine the value of `GRADES[2]`.  **\[1\]**

{{< expand "Markscheme" >}}

*Award **max** \[1\].*
- 5; 
{{< /expand >}}


(a.iv) State the minimum mark necessary to achieve Grade 7.  **\[1\]**

{{< expand "Markscheme" >}}

*Award **max** \[1\].*
- 60; 
{{< /expand >}}

---

**A grade of 1 is a failing grade. Each student who receives a failing grade must re-sit the examination.**



(b) Construct an algorithm in pseudocode to fill the one-dimensional string array `RESIT` with the names of students who must re-sit the examination. **\[3\]**

{{< expand "Markscheme" >}}

*Award **max** \[3\].* 
- *Award \[1\] for a correct loop;*
- *Award \[1\] for checking if a failing grade;*
- *Award \[1\] correct appending Student's name to RESIT list;*
<br><br>  

```python
RESIT = []

for i in range(len(GRADES)):
    if GRADES[i] == 1:
        RESIT.append(STUDENTS[i])
```

{{< /expand >}}


</div>

---

**Stacks + Queues**

<div style="margin-left: 20px">


Identify two applications of a stack. **[2]**

{{< expand "Answer" >}}
Award [2 max]:
- Running recursive processes.
- Holding return memory addresses / function call.
- Expression evaluation and conversion / evaluating arithmetic expressions.
- String reversal.
- Interrupt handling.
- Undo / redo in gaming / any other example.
- Backwards navigation on a web browser.
- Backtracking path in algorithms.
- Stack-based parsing algorithms.
- Reversing a queue.
- Depth-first search algorithms.
{{< /expand >}}


Identify two applications of queues in computing. **[2]**
{{< expand "Answer" >}}
Award [2 max]:
- Print queue (serving requests on a shared printer) / spooling in printer.
- CPU task scheduling.
- Handling of interrupts (in the same order as they arrive).
- Buffer for devices like keyboard.
- Queues in routers / switches.
- Mail queues.
- Simulation / computer modeling of physical queues (e.g., a customer waiting line in a supermarket queue, a call center where technical personnel take calls and provide service, etc.).
- Handling website traffic / network congestion.
- Maintaining playlist in media player.

Note: Accept other appropriate examples of applications of queues in computing.
{{< /expand >}}



Outline the purpose of the stack access method `isEmpty()`. **[2]**

{{< expand "Answer" >}}
Award [2 max]:
- `isEmpty()` returns a Boolean value `True` if the stack size is 0, else it returns `False`.
- It is used/called in conditions in `if`/`while` statements or before an attempt is made to remove a value from the stack.
- Prevents performing operations on an empty stack / prevents stack underflow error.
{{< /expand >}}

---

**The stack TOWNS holds several town names, and the name “Cardiff”is on the top of the TOWNS stack.**   

**An algorithm is needed that will reverse the contents of the TOWNS stack. The name
“Geneva” should be on top of the `TOWNS` stack after reversing its contents.**

<div style="margin-left: 40px">

{{< figure src="images/courses/abstract_data_structures/towns_stack_reversal.png" width="70%">}}

Construct an algorithm that will reverse the `TOWNS` stack using an empty queue. **[5]**

{{< expand "Answer" >}}
Award [5 max]:
- Award [1] for correct use of stack and queue access methods (`isEmpty()`, `push()`, `pop()`, `enqueue()`, `dequeue()`).
- Award [1] for looping through the `TOWNS` stack.
- Award [1] for taking an element from the top of the `TOWNS` stack.
- Award [1] for enqueuing the value popped from the `TOWNS` stack to the `TEMP` queue.
- Award [1] for looping through the `TEMP` queue and pushing the dequeued value back onto the `TOWNS` stack.

Example:
```python
loop while not TOWNS.isEmpty()
    X = TOWNS.pop()
    TEMP.enqueue(X) // TEMP is an empty queue
end loop

loop while not TEMP.isEmpty()
    Y = TEMP.dequeue()
    TOWNS.push(Y)
end loop
```

{{< /expand >}}

</div>

---

**A computer science student is coding and running a program while several documents, such as essays, lab reports and homework, are being printed out.**

<div style="margin-left: 40px">


(a) Define the term queue as a data structure. **[1]**

{{< expand "Answer" >}}
Award [1 max]:
- A data structure in which items are added to the tail/rear (one end) and removed from the head/front (another end).
- First In First Out (FIFO) data structure.
{{< /expand >}}

(b) Identify two different queues used in the given scenario. **[2]**

{{< expand "Answer" >}}
Award [2 max]:
- Print queue.
- Keyboard queue.

Accept any other job queue (e.g., program is running).
{{< /expand >}}

(c) Identify one characteristic of a queue. **[1]**

{{< expand "Answer" >}}
Award [1 max]:
- A linear (abstract) data structure.
- First In First Out (FIFO).
- Elements can only be added at one end (rear/tail) and removed from the other (front/head).
- Once a new element is inserted into the queue (enqueue), all the elements inserted before it must be removed (dequeue) to remove the new element.
{{< /expand >}}

</div>

</div>

---

### [B2.4: Programming Algorithms]

**Searching Algorithms**

<div style="margin-left: 20px">


Identify **two** types of searching algorithm.  **\[2\]**

{{< expand "Markscheme" >}}

*Award **\[2 max\]***
- Linear/sequential search;
- Binary search; <br><br>  ***Note:** Award other suitable responses such as Jump search, Interpolation search, Exponential search, etc.* 
{{< /expand >}}


State **one** algorithm that could be used to arrange the values in a linear array from the lowest to highest value.  **\[1\]**

{{< expand "Markscheme" >}}

*Award **\[1 max\]***
-  Sorting algorithm;
- Bubble sort;
- Selection sort;
- Insertion sort;
- Shell sort;
- Merge sort;
- Quick sort;
- Heap sort; 
{{< /expand >}}


Compare and contrast the bubble sort algorithm and the selection sort algorithm.  **\[4\]**

{{< expand "Markscheme" >}}

*Award **\[4 max\]***
<br><br>  *Note: At least one similarity and one difference to be mentioned* ***Similarities*:**\ Both use nested loops, (each time reducing the inner loop);
- Both have the same worst case time complexity ( O(n^2^) );
- Both perform in place sorting directly within the array (without requiring additional data structures / memory); ***Differences*:**\ Bubble sort works by comparing adjacent elements, swapping the elements if they are in wrong order, (repeating these steps until the array is fully sorted);
- Selection sort works by selecting the smallest (or largest) element from the unsorted portion of the array and swapping it with the first unsorted element;
- Bubble sort can exit early/ is faster if the list is already sorted;
- Selection sort will need to complete the procedure for the entire list every time;
- Bubble sort has a higher number of comparisons and swaps, making it slower compared to selection sort for larger datasets;
- Bubble sort has a best-case time complexity O(n) whereas Selection sort has a best-case time complexity O(n^2^); 
{{< /expand >}}

</div>

### [B3 Object-oriented Programming]


**A car rental company has offices in cities in Spain and Portugal. It manages its cars as a large, unsorted collection of rental objects.**

<div style="margin-left: 20px">


The following UML diagram describes the current main Rental class. Fuel type and transmission type were chosen to be Boolean because they have two choices: petrol or diesel for fuel type, and manual or automatic for transmission type.

The brand and the model of the car are stored together as one string brandModel. Typically the company has many cars of the same brand and model.

{{< figure src="images/courses/java/rental_class_uml.png" width="70%">}}


(a) Outline the general nature of an object. **[2]**

{{< expand "Answer" >}}
Award [2 max].
* an object is an abstract entity;
* consists of data/attributes/properties;
* has methods/behaviour/actions on (that data/attributes/properties);
* An object occupies memory / has a lifecycle;
* An object is an instance of a class;
{{< /expand >}}


(b) State one mutator method to be included in the class Rental. **[1]**

{{< expand "Answer" >}}
Award [1 max].
Any instance variable with the prefix 'set' and ( ) such as:
* setNumberPlate(numberPlate);
* setPricePerDay(pricePerDay);
* setRentalClass(rentalClass);
* setYear(year);
* SetBrandModel(brandModel);
* SetFuelType(fuelType);
* SetTransmissionType(transmissionType);

Note: Ignore the parameter and semi colon.
{{< /expand >}}

(c) Construct the code for the accessor method getBrandModel(). **[2]**

{{< expand "Answer" >}}
Award [2 max].
* correct method definition;
* correct return of private attribute;

Example answer:
```python
def get_brand_model(self):
    return self.__brand_model
```
{{< /expand >}}



(d) Outline one purpose of a default constructor. **[2]**

{{< expand "Answer" >}}
Award [2 max].

* A default constructor instantiates an object of a class;
* with null or default values (for the instance variables/attributes);
* without using any parameter;
{{< /expand >}}




---

**The rental car company stores a list of the rental cars in the list `CARS`**

<div style="margin-left: 40px">

(e) Construct code to sort the contents of the list CARS into ascending numerical order according to the year using the bubble sort algorithm.  **[5]**

{{< expand "Answer" >}}

- correct outer loop;
- correct inner loop;
- correctly comparing adjacent elements of CARS list using year accessor;
- correctly swapping elements;  
- Swapping contents in CARS array if required;

```python
for i in range(len(CARS)):
    for j in range(0, len(CARS) - i - 1):
        if CARS[j].getYear() > CARS[j + 1].getYear():
            # Swap the objects in the list
            temp = CARS[j]
            CARS[j] = CARS[j + 1]
            CARS[j + 1] = temp
```

{{< /expand >}}



---


(f) Construct the code that will take the list `CARS` and output a new list that contains every `brandModel` that is available without duplication. You may not use the `in` keyword for lists. **[7]** 

{{< expand "Answer" >}}
Award [7 max].

* Award [1] for initialization of unique_brand list
* Award [1] for loop through `CARS`
* Award [1] for use of accessor method for brand model
* Award [1] for inner loop for each unique_brand
* Award [1] for correctly flagging duplication
* Award [1] for adding brand to unique_brand if not duplicate
* Award [1] for printing unique_brand

Example answer:

```python
unique_brands = []

for car in CARS:
    current_brand = car.get_brand_model()
    
    is_duplicate = False
    for brand in unique_brands:
        if brand == current_brand:
            is_duplicate = True
            
    if not is_duplicate:
        unique_brands.append(current_brand)

print(unique_brands)
```
{{< /expand >}}




</div>
</div>