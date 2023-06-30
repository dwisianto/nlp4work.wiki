- http://lcl.uniroma1.it/wsdeval/
- https://sapienzanlp.github.io/xl-wsd/
- http://lcl.uniroma1.it/wsdeval/systems

```
Alessandro Raganato, Jose Camacho-Collados and Roberto Navigli.
[Word Sense Disambiguation: A Unified Evaluation Framework and Empirical Comparison.](http://lcl.uniroma1.it/wsdeval/data/EACL17_WSD_EvaluationFramework.pdf)
Proceedings of EACL 2017, Valencia, Spain
```

# xl-wsd

- https://sapienzanlp.github.io/xl-wsd/
- https://github.com/SapienzaNLP/xl-wsd-code
- [17609-Article Text-21103-1-2-20210518.pdf](https://github.com/dwisianto/nlp4work/files/11911322/17609-Article.Text-21103-1-2-20210518.pdf)

```
@inproceedings{pasini-etal-xl-wsd-2021,
  title={ {XL-WSD}: An Extra-Large and Cross-Lingual Evaluation Framework for Word Sense Disambiguation.},
  author={Pasini, Tommaso and Raganato, Alessandro and Navigli, Roberto},
  booktitle={Proc. of AAAI},
  year={2021}
}
```


Download and install WordNet. In case you do not want to move WordNet to the /opt/ directory, then set the WORDNET_PATH variable in src/datasets/__init__.py to the full path of your WordNet-3.0 directory.

```
cd /tmp
wget http://wordnetcode.princeton.edu/3.0/WordNet-3.0.tar.gz
tar xvzf WordNet-3.0.tar.gz
sudo mv WordNet-3.0 /opt/
rm WordNet-3.0.tar.gz
```

