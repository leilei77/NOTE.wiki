# Language Model
I want to train language models for both general domain and in-domain so that to sample out training data. There're several language model toolkits working with Moses. 
[MOSES-Building a Language Model](http://www.statmt.org/moses/?n=FactoredTraining.BuildingLanguageModel#ntoc20)
SRILM is said to be more regularized, while KenLM is said to be faster and easier. So I decide to try KenLM.
## KenLM
[KenLM](https://kheafield.com/code/kenlm/)
It's said to be better to use ./bjam to compile but I don't know how. So I just followed the instruction on the main page of KenLM.
1. Install
I created an environment kenlm first.(see https://kheafield.com/code/kenlm/)  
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




