# ICE-1 - Word Frequency Distribution

## Import packages

   
    from bs4 import BeautifulSoup

    import urllib.request

    import nltk

    from nltk.corpus import stopwords

    from wordcloud import WordCloud

    import matplotlib.pyplot as plt

## Retrieve text, filter HTML content and split the text to generate tokens/list of words

    
    response = urllib.request.urlopen('https://en.wikipedia.org/wiki/History_of_SpaceX')

    #Read the HTML content from the response object

    html = response.read()

    # Create a beautiful soup object by passing the html content object in the argument. 

    soup = BeautifulSoup(html,"html5lib")

    #Eliminate html syntactical tags and data.

    text = soup.get_text(strip=True)

    #Split the text to form tokens/ list of words

    tokens = [t for t in text.split()]
    

## Use FreqDist class from nltk package to generate the frequencies related to each word in the token list

    
    freq = nltk.FreqDist(tokens)

    for key,val in freq.items():
      print (str(key) + ':' + str(val))
    

## Function that identifies words that have frequency count < 5 and creates a token list


     def lessthan5(f):

       fr_tokens=[]

       for key,val in f.items():

         if (val < 5):

            fr_tokens.append(key)

       return fr_tokens
    

## Without eliminating stopwords from the wordlist

    #Call "lessthan5" function to generate a list of words that have frequency count less than 5

    del_tokens=lessthan5(freq)

    f_tokens=tokens[:]

    # eliminate the words that have frequency count less than 5

    for f in del_tokens:

      f_tokens.remove(f)

    #Generate frequency distribution object from the filtered token list

    freq_tokens = nltk.FreqDist(f_tokens)

    #Plot the frequency distribution for the top 10 words that have highest frequency

    freq_tokens.plot(10,cumulative=False)