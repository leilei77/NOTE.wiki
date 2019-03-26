# Language Model
I want to train language models for both general domain and in-domain so that to sample out training data. There're several language model toolkits working with Moses. 
[MOSES-Building a Language Model](http://www.statmt.org/moses/?n=FactoredTraining.BuildingLanguageModel#ntoc20)
SRILM is said to be more regularized, while KenLM is said to be faster and easier. So I decide to try KenLM.
## KenLM
[KenLM](https://kheafield.com/code/kenlm/)
It's said to be better to use ./bjam to compile but I don't know how. So I just followed the instruction on the main page of KenLM.
1. Install   
I created an environment kenlm first.  
I just installed all packages mentioned on main page, not the dependencies page. It's said that for query only, ./compile_query_only.sh is OK, but I haven't tried that.  
conda install boost zlib  
conda install -c terhorst gperftools-tcmalloc-minimal  
conda install -c anaconda bzip2  
conda install -c anaconda xz  
wget http://kheafield.com/code/kenlm.tar.gz  
tar -xzvf kenlm.tar.gz  
mkdir/build  
cd kenlm/build  
cmake ..  
make -j2  
2. Train  
usr@host:~/kenlm$ build/bin/lmplz -o 3 --verbose_header --text /training_data --arpa /training_result.arpa  
3. Test  
usr@host:~/kenlm$ build/bin/query /training_result.arpa -v sentence < /test_data > /test_result  

>Training result:    
Token count: 3540619  
Smoothing: Modified Kneser-Ney  
\data\  
ngram 1=24579  
ngram 2=634699  
ngram 3=1778129  
\1grams  
-3.5130017	open	-0.48820114  
-4.0560136	allow	-0.48078513  
-4.328501	diverse	-0.29188713  
-4.444829	participate	-0.4965791  
-3.8640995	putting	-0.47279015  
-4.225194	user	-0.3419979  
-3.4828587	needs	-0.55121267  
-3.9172647	road	-0.33781397  
...  

>Test result(by sentence)    
Total: -44.795948 OOV: 0  
Total: -21.337404 OOV: 0  
Total: -24.827385 OOV: 0  
Total: -21.620977 OOV: 0  
Total: -19.17395 OOV: 0  
Total: -20.071213 OOV: 0  
Total: -25.754675 OOV: 0  
Total: -11.991246 OOV: 0  
Total: -66.11738 OOV: 0  
Total: -34.246433 OOV: 0  
...  
Perplexity including OOVs:	98.39399963816734  
Perplexity excluding OOVs:	97.60962168455337  
OOVs:	31  
Tokens:	40017  


