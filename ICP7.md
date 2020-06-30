**ICP 7**

**Rahul babu bichinepally**

**class id:5**

**Lesson Overview:**
In this lesson we will focuson text processing like unigram, bigram, trigram, tokenization, pos tagging, lemmatization, normalization, entity extraction, language model. Learning these features will help us for more meaningful project as document classification, spelling corrector, document summarization, etc.

**Use Case Description:** In this use case, we will learn how to correct the mistyped of words in a sentence.Spelling corrector is about using some of the NLP features we learned during the class, then correcting a mistyped word. Thus, students cansee the right application of these features in a project.

**Programming elements:** Basic NLP techniques like unigram, bigram, trigram, tokenization, pos tagging, lemmatization, normalization, entity extraction, language model

**Source Code:** https://umkc.box.com/s/8vygyn9iqj8ut6k8vn434jmpfoldde20

**in class programming:** In class, we further work on the tokenization, pos-tagging, entity extraction, bigram and trigram .For all the exercises import the right module from NLTK. You need to go through the slides to find them.

1. Change the classifier in the given code to
* .  SVMand see how accuracy changes

* . change the tfidfvectorizer to use bigram and see how the accuracy changes .TfidfVectorizer(ngram_range=(1,2))

* . Setargument stop_words='english'and see how accuracy changes

2. Extract the following web URL text using BeautifulSouphttps://en.wikipedia.org/wiki/Google

3. Save it in input.txt

4. Apply the following on the “input.txt”and show output:

a. Tokenization

b. POS

c. Stemming

d. Lemmatization 

e. Trigram

f. Named Entity Recognition

firstly ,we will prepare the training and testing data.then by using TF-IDF vectorizer to transform the data and train it using SVM model.

Later we predicted the output using the testing data and calculated the Accuracy score.
We compared these results

![](https://github.com/rahul1555/python-2020/blob/master/ICP7/documentation/1.png)
![](https://github.com/rahul1555/python-2020/blob/master/ICP7/documentation/2.png)
![](https://github.com/rahul1555/python-2020/blob/master/ICP7/documentation/3.png)

We used the Beautifulsoup to scrape the Google page of wikipedia and stored the result in a input file and performed the NLP features like Tokenization, POS, Stemming, Lemmatization, Trigram, Named Entity Recognition on the data.

![](https://github.com/rahul1555/python-2020/blob/master/ICP7/documentation/Annotation%202020-06-30%20160659.png)
![](https://github.com/rahul1555/python-2020/blob/master/ICP7/documentation/Annotation%202020-06-30%20160720.png)
![](https://github.com/rahul1555/python-2020/blob/master/ICP7/documentation/Annotation%202020-06-30%20160734.png)
![](https://github.com/rahul1555/python-2020/blob/master/ICP7/documentation/7.png)
![](https://github.com/rahul1555/python-2020/blob/master/ICP7/documentation/8.png)
![](https://github.com/rahul1555/python-2020/blob/master/ICP7/documentation/9.png)
![](https://github.com/rahul1555/python-2020/blob/master/ICP7/documentation/10.png)