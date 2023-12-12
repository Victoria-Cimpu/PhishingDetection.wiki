# Welcome to the PhishingDetection wiki!

# How to run 
## Get URLs (data_collection_get_url.py)
1.	Run the program
2.	The user will be prompted for a URL
3.	Based on the given URL, the program will get related certificates from crt.sh 
4.	The URL of the certificates will be printed in the terminal 

## Get features (data_collection.py)
1.	Add all URLs for feature extraction to **url_to_scan.txt** <br>
For annotation: <br>
Indicate if the URL is benign via adding “_**--benign--**_” in front of it <br> 
Otherwise the URL is assumed to be phishing 
2.	Run the program 
3.	The program will retrieve the feature data for all the URLs in url_to_scan.txt
4.	The program will print the feature data or the error message (if the feature extraction fails) for the URL in the terminal 
5.	If the feature extraction is successful, the features are stored in : **data.cvs** 

## Train the ML model (train_model.py) 
1.	Run the program 
2.	The program will train the model based on the features extracted <br>
Currently data is taken from : https://raw.githubusercontent.com/Victoria-Cimpu/UrlPhishingData/main/data.csv
3.	(The code to perform a cross validation and print the results can be uncommented in the program) 
4.	The model will be saved in **phish_classifier_model.pkl**

## Phishing checker (phishing_checker.py) 
1.	Run the program 
2.	The user will be prompted for a URL
3.	The program will retrieve the saved ML model
4.	The program will retrieve URLs based on the given URL and perform feature extraction on them 
5.	Based on the features extracted, the model will predict the URLs most likely to be phishing 
6.	The program will print the URLs in descending order of the model confidence, along with the URL scan link, so the user can investigate the URLs themselves. 

# Future improvements 
## More data to better train the model 
Since the ML model uses a data driven approach, the more annotated data used to train the model, the more accurate it will be. 

## Less hardcoding 
Due to time constraints, several values are hardcoded into the programs. However, in the future, these values can be options modifiable by the user when they run the program. For example, the number of top words used for data collection (currently set to 10) or the name of the files used to store the data collected (currently set to data.cvs for data_collection.py and data_test.py for phising_checker.py). 

## More efficient data retrieval 
Currently the method for retrieving the urlscan API information is quite slow since it involves the program waiting for the API page to be set up. In the future, this process can be optimized to be faster, while still remaining within the API’s restriction of 20 requests per minute. 

