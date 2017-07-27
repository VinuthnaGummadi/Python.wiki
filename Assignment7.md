## Assignment 7

Input of the project is one text file. Use the simple approach below to summarize a text file:
1. Read the file
2. Remove all the words like “a the ! ? ...” Which does not have meaning using stopwords in NLTK
3. Using Lemmatization, apply lemmatization on the remaining words
4. Using POS, remove all the verbs
5. Calculate the word frequency of the remining words
6. Choose top five words that has been repeated most
7. Go through the original text that you had in the file
8. Find all the sentences with those most repeated words
9. Extract those sentences and concatenate
10. Enjoy the summarization

## Source:

import nltk
from nltk.corpus import stopwords
from nltk.tokenize import word_tokenize
from nltk.stem import WordNetLemmatizer

words = file('text.txt').read()
print "Words in the file are: \n"
print words

#nltk.download('all')
print "After removing all stopwords: \n"

stop_words = set(stopwords.words("english"))
custom_stopwords = set(('(', ')', '.',',','?','The','[',']'))
all_stopwords = stop_words | custom_stopwords
swords =word_tokenize(words)
filtered_sentence = []
for w in swords:
    if w not in all_stopwords and not w.isdigit() and len(w)>1:
        filtered_sentence.append(w)

print filtered_sentence

print "\n\n"
print "After Lemmatization:\n"
lemmatize = WordNetLemmatizer()
lem_words = []
for w in filtered_sentence:
    lem_words.append(lemmatize.lemmatize(w, pos='v'))
print lem_words

print "\n\n"
print "POS verbs are:"

print nltk.pos_tag(lem_words)
print "After removal of POS verbs:\n"
for tag in nltk.pos_tag(lem_words):
    if(tag[1].startswith('VB')):
        lem_words.remove(tag[0])
print lem_words

print "\n\n"
print "Most Common words are:\n"
fdist = nltk.FreqDist(lem_words)

for w, frequency in fdist.most_common(50):
    print(u'{}-{}'.format(w, frequency))

print "\n\n"

print "Top 5 most frequent words"
print "\n"

for w, frequency in fdist.most_common(5):
    print(u'{}-{}'.format(w, frequency))

print "Most repeated words in the file:\n"
filedist = nltk.FreqDist(swords)
file_rep_words=[]
for w, frequency in filedist.most_common(5):
    print(u'{}-{}'.format(w, frequency))
    file_rep_words.append(w)

print "Most Frequent Words in file are:\n"
print file_rep_words

## Output:

C:\Python27\python.exe S:/GIT-Python/Python/PhytonProject/Assignment7/Source/nl.py
Words in the file are: 

Computer programming (often shortened to programming) is a process that leads from an original formulation of a computing problem to executable computer programs. Programming involves activities such as analysis, developing understanding, generating algorithms, verification of requirements of algorithms including their correctness and resources consumption, and implementation (commonly referred to as coding[1][2]) of algorithms in a target programming language. Source code is written in one or more programming languages. The purpose of programming is to find a sequence of instructions that will automate performing a specific task or solving a given problem. The process of programming thus often requires expertise in many different subjects, including knowledge of the application domain, specialized algorithms, and formal logic.
After removing all stopwords: 

['Computer', 'programming', 'often', 'shortened', 'programming', 'process', 'leads', 'original', 'formulation', 'computing', 'problem', 'executable', 'computer', 'programs', 'Programming', 'involves', 'activities', 'analysis', 'developing', 'understanding', 'generating', 'algorithms', 'verification', 'requirements', 'algorithms', 'including', 'correctness', 'resources', 'consumption', 'implementation', 'commonly', 'referred', 'coding', 'algorithms', 'target', 'programming', 'language', 'Source', 'code', 'written', 'one', 'programming', 'languages', 'purpose', 'programming', 'find', 'sequence', 'instructions', 'automate', 'performing', 'specific', 'task', 'solving', 'given', 'problem', 'process', 'programming', 'thus', 'often', 'requires', 'expertise', 'many', 'different', 'subjects', 'including', 'knowledge', 'application', 'domain', 'specialized', 'algorithms', 'formal', 'logic']



After Lemmatization:

['Computer', u'program', 'often', u'shorten', u'program', 'process', u'lead', 'original', 'formulation', u'compute', 'problem', 'executable', 'computer', u'program', 'Programming', u'involve', 'activities', 'analysis', u'develop', u'understand', u'generate', 'algorithms', 'verification', 'requirements', 'algorithms', u'include', 'correctness', 'resources', 'consumption', 'implementation', 'commonly', u'refer', u'cod', 'algorithms', 'target', u'program', 'language', 'Source', 'code', u'write', 'one', u'program', 'languages', 'purpose', u'program', 'find', 'sequence', 'instructions', 'automate', u'perform', 'specific', 'task', u'solve', u'give', 'problem', 'process', u'program', 'thus', 'often', u'require', 'expertise', 'many', 'different', u'subject', u'include', 'knowledge', 'application', 'domain', u'specialize', 'algorithms', 'formal', 'logic']



POS verbs are:
[('Computer', 'NNP'), (u'program', 'NN'), ('often', 'RB'), (u'shorten', 'JJ'), (u'program', 'NN'), ('process', 'NN'), (u'lead', 'VBP'), ('original', 'JJ'), ('formulation', 'NN'), (u'compute', 'NN'), ('problem', 'NN'), ('executable', 'JJ'), ('computer', 'NN'), (u'program', 'NN'), ('Programming', 'NNP'), (u'involve', 'NN'), ('activities', 'NNS'), ('analysis', 'VBP'), (u'develop', 'VB'), (u'understand', 'JJ'), (u'generate', 'NN'), ('algorithms', 'NN'), ('verification', 'NN'), ('requirements', 'NNS'), ('algorithms', 'VBP'), (u'include', 'VBP'), ('correctness', 'JJ'), ('resources', 'NNS'), ('consumption', 'NN'), ('implementation', 'NN'), ('commonly', 'RB'), (u'refer', 'VBP'), (u'cod', 'JJ'), ('algorithms', 'JJ'), ('target', 'NN'), (u'program', 'NN'), ('language', 'NN'), ('Source', 'NNP'), ('code', 'NN'), (u'write', 'VBP'), ('one', 'CD'), (u'program', 'NN'), ('languages', 'VBZ'), ('purpose', 'JJ'), (u'program', 'NN'), ('find', 'VBP'), ('sequence', 'NN'), ('instructions', 'NNS'), ('automate', 'VBP'), (u'perform', 'NN'), ('specific', 'JJ'), ('task', 'NN'), (u'solve', 'VBP'), (u'give', 'VB'), ('problem', 'NN'), ('process', 'NN'), (u'program', 'NN'), ('thus', 'RB'), ('often', 'RB'), (u'require', 'VBP'), ('expertise', 'RB'), ('many', 'JJ'), ('different', 'JJ'), (u'subject', 'JJ'), (u'include', 'VBP'), ('knowledge', 'NN'), ('application', 'NN'), ('domain', 'NN'), (u'specialize', 'VB'), ('algorithms', 'JJ'), ('formal', 'JJ'), ('logic', 'NN')]
After removal of POS verbs:

['Computer', u'program', 'often', u'shorten', u'program', 'process', 'original', 'formulation', u'compute', 'problem', 'executable', 'computer', u'program', 'Programming', u'involve', 'activities', u'understand', u'generate', 'verification', 'requirements', 'algorithms', 'correctness', 'resources', 'consumption', 'implementation', 'commonly', u'cod', 'algorithms', 'target', u'program', 'language', 'Source', 'code', 'one', u'program', 'purpose', u'program', 'sequence', 'instructions', u'perform', 'specific', 'task', 'problem', 'process', u'program', 'thus', 'often', 'expertise', 'many', 'different', u'subject', 'knowledge', 'application', 'domain', 'algorithms', 'formal', 'logic']



Most Common words are:

program-7
algorithms-3
often-2
process-2
problem-2
domain-1
code-1
sequence-1
thus-1
one-1
involve-1
Source-1
computer-1
expertise-1
formulation-1
subject-1
executable-1
requirements-1
knowledge-1
consumption-1
implementation-1
shorten-1
application-1
formal-1
resources-1
cod-1
activities-1
Programming-1
different-1
understand-1
purpose-1
generate-1
instructions-1
task-1
compute-1
target-1
language-1
many-1
correctness-1
commonly-1
specific-1
perform-1
Computer-1
verification-1
logic-1
original-1



Top 5 most frequent words


program-7
algorithms-3
often-2
process-2
problem-2
Most repeated words in the file:

of-8
,-7
a-6
programming-6
.-5
Most Frequent Words in file are:

['of', ',', 'a', 'programming', '.']

Process finished with exit code 0

