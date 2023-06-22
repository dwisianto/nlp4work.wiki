
- https://github.com/danlou/LMMS
- https://github.com/danlou/LMMS/tree/LMMS_ACL19

# LMMS19

- https://storage.googleapis.com/bert_models/2018_10_18/cased_L-24_H-1024_A-16.zip
-

# LMMS

```
python scripts/embed_annotations.py -nlm_id albert-xxlarge-v2 -sense_level sensekey -dataset semcor_uwa10 -weights_path data/weights/lmms-sp-wsd.albert-xxlarge-v2.weights.txt -layer_op ws -out_path data/vectors/sc_uwa10-sp-wsd.albert-xxlarge-v2.vectors.txt
python scripts/extend_sensekeys.py -sup_sv_path data/vectors/sc_uwa10-sp-wsd.albert-xxlarge-v2.vectors.txt -ext_mode lexname -out_path data/vectors/sc_uwa10-extended-sp-wsd.albert-xxlarge-v2.vectors.txt
python scripts/embed_glosses.py -nlm_id albert-xxlarge-v2 -sense_level sensekey -weights_path data/weights/lmms-sp-wsd.albert-xxlarge-v2.weights.txt -layer_op ws -out_path data/vectors/glosses-sp-wsd.albert-xxlarge-v2.vectors.txt
python scripts/embed_glosses.py -v1_path data/vectors/sc_uwa10-extended-sp-wsd.albert-xxlarge-v2.vectors.txt -v2_path data/vectors/glosses-sp-wsd.albert-xxlarge-v2.vectors.txt -out_path data/vectors/lmms-sp-wsd.albert-xxlarge-v2.vectors.txt
```

## Training Data

```
http://lcl.uniroma1.it/wsdeval/training-data
```

### Step1

```
python scripts/embed_annotations.py -nlm_id albert-xxlarge-v2 -sense_level sensekey -dataset semcor_uwa10 -weights_path data/weights/lmms-sp-wsd.albert-xxlarge-v2.weights.txt -layer_op ws -out_path data/vectors/sc_uwa10-sp-wsd.albert-xxlarge-v2.vectors.txt
```


python scripts/embed_annotations.py 

- -nlm_id albert-xxlarge-v2 
- -sense_level sensekey 
- -dataset semcor_uwa10 
- -weights_path data/weights/lmms-sp-wsd.albert-xxlarge-v2.weights.txt 
- -layer_op ws 
- -out_path data/vectors/sc_uwa10-sp-wsd.albert-xxlarge-v2.vectors.txt



### Step2


```
python scripts/extend_sensekeys.py -sup_sv_path data/vectors/sc_uwa10-sp-wsd.albert-xxlarge-v2.vectors.txt -ext_mode lexname -out_path data/vectors/sc_uwa10-extended-sp-wsd.albert-xxlarge-v2.vectors.txt
```

python scripts/extend_sensekeys.py 
- -sup_sv_path data/vectors/sc_uwa10-sp-wsd.albert-xxlarge-v2.vectors.txt 
- -ext_mode lexname 
- -out_path data/vectors/sc_uwa10-extended-sp-wsd.albert-xxlarge-v2.vectors.txt

### Step3

```
python scripts/embed_glosses.py -nlm_id albert-xxlarge-v2 -sense_level sensekey -weights_path data/weights/lmms-sp-wsd.albert-xxlarge-v2.weights.txt -layer_op ws -out_path data/vectors/glosses-sp-wsd.albert-xxlarge-v2.vectors.txt
```

python scripts/embed_glosses.py 
- -nlm_id albert-xxlarge-v2 
- -sense_level sensekey 
- -weights_path data/weights/lmms-sp-wsd.albert-xxlarge-v2.weights.txt 
- -layer_op ws -out_path data/vectors/glosses-sp-wsd.albert-xxlarge-v2.vectors.txt


### Step4

```
python scripts/embed_glosses.py -v1_path data/vectors/sc_uwa10-extended-sp-wsd.albert-xxlarge-v2.vectors.txt -v2_path data/vectors/glosses-sp-wsd.albert-xxlarge-v2.vectors.txt -out_path data/vectors/lmms-sp-wsd.albert-xxlarge-v2.vectors.txt
```

python scripts/embed_glosses.py 
- -v1_path data/vectors/sc_uwa10-extended-sp-wsd.albert-xxlarge-v2.vectors.txt 
- -v2_path data/vectors/glosses-sp-wsd.albert-xxlarge-v2.vectors.txt 
- -out_path data/vectors/lmms-sp-wsd.albert-xxlarge-v2.vectors.txt
