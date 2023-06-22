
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
#https://github.com/google/sentencepiece#installation


#git clone https://github.com/danlou/bert-disambiguation.git
#pip3 install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu117
#conda create -n p9 python=3.9
#curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

### python coarsewsd20_reader.py


```
# python create_1nn_vecs.py -nlm_id bert-base-uncased -dataset_id CoarseWSD-20 -out_path vectors/CoarseWSD-20.bert-base-uncased.txt
# pip3 install transformers --no-binary :all:
# https://github.com/huggingface/transformers/issues/2831
```