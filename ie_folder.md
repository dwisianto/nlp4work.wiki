
```
from bs4 import BeautifulSoup
from pypdf import PdfReader
# constants
number_of_retry = 2
char_pos = 80

# sent_len_char = 10
# keyword matching
# KEYWORD_SPAN_LENGTH = 100

# keyword_list = ['hour', 'fee', 'cost', 'thousand', 'million', 'billion',
#                 'trillion', 'percent', 'dollar', r'\\$', r'\\%',
#                 'research', 'paper', 'economic analysis', 'cost-benefit']
# keyword_list = ['research', 'paper', 'economic analysis', 'cost-benefit']
keyword_list = ["market failure", "information asymmetry",
                "asymmetric information", "imperfect information"]

keyword_pattern = re.compile("|".join(keyword_list), re.IGNORECASE)


class ExtractFromFolder:

    def extract_text_pdf_html(self, filename):
        """
        This extract text from pdf and htm files. Files ending with ".pdf"
        are read by "PdfReader". The function "text_extract()" extract text per page.
        The function "split()" is applied to remove some unwanted characters such as "\n"
        :param filename: path of the input file
        :return: extracted text and page number
        """
        if filename and filename.endswith('.pdf'):
            success = False
            pdf = None
            i = -1
            for i in range(number_of_retry):

                try:
                    pdf = PdfReader(filename)
                    print("Successfully read pdf {} {}".format(i, filename))
                    success = True
                    break
                except Exception as e:
                    print(filename, e)
                    LOG.info(filename)
                    LOG.info(e)
            if not success:
                LOG.error("Could not read PDF {} {}".format(i, filename))
                return None, None
            clean_text = []
            pg_num = []
            for i, p in enumerate(pdf.pages):
                # print("Page number: {}".format(i))
                pg_num.append(i + 1)
                text = p.extract_text().split() #\n
                # print("Success!")
                clean_text.append(' '.join(text))
            return clean_text, pg_num
        elif filename and filename.endswith('.htm'):
            pg_num = [1]
            with open(filename, "r") as fn:
                f = fn.read()
            htm_text = BeautifulSoup(f, "lxml").text
            print("Successfully read htm {} ".format(filename))
            clean_text = htm_text
            return clean_text, pg_num
        else:
            return None, None


    def char_pos_match(self, text):
        """
        This function extract text that contains any of the keywords in keyword_list:
        'hour', 'fee', 'cost', 'thousand', 'million', 'billion',
        'trillion', 'percent', 'dollar', r'\\$', r'\\%',
        'research', 'paper', 'economic analysis', 'cost-benefit'

        :param text: str: input text
        :return: str: text containing keyword and has 80 characters on each side of the keyword
        """
        kws = re.findall(keyword_pattern, text)
        kws = [x.lower() for x in kws]

        matched_texts = []
        matches = keyword_pattern.finditer(text)

        spans = [m.span() for m in matches]
        for sp in spans:
            if sp[0] > char_pos:
                matched_texts.append(text[sp[0] - char_pos:sp[1] + char_pos])
            else:
                matched_texts.append(text[0:sp[1] + char_pos])
        return ' '.join(matched_texts), ' '.join(list(set(kws)))

```

```
        cls = ExtractFromFolder()
        LOG.info(" my_config ")
        LOG.info(pp.pformat(my_config))
        LOG.info(str(act_config))
        LOG.info(pp.pformat(str(act_config)))
        filepath_list = [os.path.join(my_config['fdrive'],filepath)
                         for filepath in os.listdir(my_config['fdrive'])]
        filenames = [os.path.split(filename)[-1] for filename in filepath_list]
        df = pd.DataFrame({'file_path': filepath_list, 'file_name': filenames})
        df['text'], df['page_number'] = zip(*df['file_path'].map(cls.extract_text_pdf_html))
        df = df.drop(columns= ['file_path']).copy()
        exploded1 = df.explode(['text', 'page_number'])
        exploded1['sentence_number'] = list(range(len(exploded1)))
        exploded1['uid'] = exploded1.index.values.tolist()
        exploded1['case_number'] = exploded1.index.values.tolist()
        exploded1['sent_text'] = exploded1['text'].astype(str).apply(lambda x: cls.char_pos_match(x)[0])
        exploded1['sent_keyword'] = exploded1['text'].astype(str).apply(lambda x: cls.char_pos_match(x)[1])
        exploded1 = exploded1[exploded1['sent_text'].map(lambda d: len(d)) > 0].copy()
        exploded_pdf = exploded1[exploded1['file_name'].astype(str).str.endswith('.pdf')].copy()
        exploded_htm = exploded1[exploded1['file_name'].astype(str).str.endswith('.htm')].copy()
        print(pp.pformat(exploded1))
        LOG.info(exploded1.shape)
        os.makedirs(my_config["dat_dir"], exist_ok=True)
        exploded1.to_excel(os.path.join(my_config["out_dir"],
                                       "letters_scrape_from_pdf_htm.xlsx"),
                          engine='xlsxwriter', index=True)
        exploded_pdf.to_excel(os.path.join(my_config["out_dir"],
                                        "letters_scrape_from_pdf_only.xlsx"),
                           engine='xlsxwriter', index=True)
        exploded_htm.to_excel(os.path.join(my_config["out_dir"],
                                        "letters_scrape_from_htm_only.xlsx"),
                           engine='xlsxwriter', index=True)
```