
- map-apply-applymap
- https://favtutor.com/blogs/pandas-unique-values-in-column

### page_num and sent_number

```
        a_df_now[act_config.df_col_sent_txt] = a_df_now['page_txt'].apply(CommentExtractor5.extract_sentence)
        a_df_now = a_df_now.explode(act_config.df_col_sent_txt)
        a_df_now[act_config.df_col_sent_num] = a_df_now.groupby(level=0).cumcount()+1

```

### map-apply-applymap



### Ngram

https://stackoverflow.com/questions/72810210/how-to-group-by-and-get-most-frequent-ngram
https://albertauyeung.github.io/2018/06/03/generating-ngrams.html/

### DataFrame two columns and cross-validate



### groupby and transform

https://stackoverflow.com/questions/30244952/how-do-i-create-a-new-column-from-the-output-of-pandas-groupby-sum