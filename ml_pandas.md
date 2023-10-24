
- map-apply-applymap
- https://favtutor.com/blogs/pandas-unique-values-in-column

### page_num and sent_number

```


        #
        a_df_now = a_df_raw[(a_df_raw['date'] > date_start) & (a_df_raw['date'] <= date_end)]
        LOG.info(a_df_now.shape)
        a_df_now['page_txt'] = a_df_now['link'].apply(CommentExtractor5.extract_page)

        a_df_now = a_df_now.explode('page_txt')
        a_df_now[act_config.df_col_page_num] = a_df_now.groupby(level=0).cumcount() + 1
        # a_df_now.reset_index()

        # a_df_now[['page_num','page_snt']] = a_df_now['page_txt'].apply(CommentExtractor5.extract_sentence)
        a_df_now[act_config.df_col_sent_txt] = a_df_now['page_txt'].apply(CommentExtractor5.extract_sentence)
        a_df_now = a_df_now.explode(act_config.df_col_sent_txt)
        a_df_now[act_config.df_col_sent_num] = a_df_now.groupby(level=0).cumcount() + 1

        #
        out_name = TestComment5.df3_name + "_" + date_start + "_"+ date_end
        a_df_now.to_pickle(os.path.join(act_config.out_dir,out_name+'.pkl'))
        with pd.ExcelWriter(os.path.join(act_config.out_dir, out_name+'.xlsx'),
                            engine='xlsxwriter',
                            engine_kwargs={'options': {'strings_to_urls': False}}) as writer:
            a_df_now.to_excel(writer)

```

### map-apply-applymap



### Ngram

https://stackoverflow.com/questions/72810210/how-to-group-by-and-get-most-frequent-ngram
https://albertauyeung.github.io/2018/06/03/generating-ngrams.html/

### DataFrame two columns and cross-validate



### groupby and transform

https://stackoverflow.com/questions/30244952/how-do-i-create-a-new-column-from-the-output-of-pandas-groupby-sum