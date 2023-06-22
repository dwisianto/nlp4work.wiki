
```
#
ACD_ID=p9b
echo "conda deactivate"
echo "conda create -n ${ACD_ID} python=3.9"
pip3 install nltk
pip3 install lxml
pip3 install gensim
pip3 install vectorspace
pip3 install transformers_encoder
pip3 install sentencepiece
pip3 install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu117

```