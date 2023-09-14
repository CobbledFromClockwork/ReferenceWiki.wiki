# To Do List
* Reportlab Page Numbers is unintegrated
* Whittle down the Py File
* Logging has code blocks formatted incorrectly


# Imports
## Absolute
* Python only has access to the Filepaths listed in its Path variable. This includes the default location as well as the location of the File it is currently in (**currently** , meaning that this Filepath will be lost when the Scope leaves the File)
* You have access to Python Standard Library Packages as well as any Packages you have installed in your Virtual Environment
```python
import sys
import os
import numpy
import pandas
```
## Relative
* You will use the packages "os" and "sys" and the special Object __file__ to acquire the Filepath to the .PY file you are currently in. Then you will add that Filepath to your Path Variable
* The code block below assumes that there is a folder "modules" containing the Python Files you wish to import
```python
"""
Import Requirements
"""
import sys
import os

sys.path.append(os.path.realpath(__file__)).split('modules')[0] + "modules/folder1/"
sys.path.append(os.path.realpath(__file__)).split('modules')[0] + "modules/folder2/"
```


# Logging
* Imports
    * logging
    * time
    * sys
* This tutorial uses 3 Files
    * "config.py"
        * Write a Function to make Logging Class Objects
        * Write a Function to de/crease the indent in the logged text
        * Initialize the Logging Class Object 
        * Define to where the log Files are written
```python
"""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""
""""""  Declare Imports 
"""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""



import logging
import time
import sys



"""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""
""""""  Define Functions 
"""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""



def make_a_logger(
    name_of_logger , log_file_path , logging_level , console_output
    ) :
    """
    name_of_logger
        type = string

    log_file_path
        type = string

    logging_level
        type = 

    console_output
        type = bool
    """
    
    # Make a logging-class object , name_of_logger
    l = logging.getLogger( name = name_of_logger )
    
    # Define where the log files will be located , also write to a new file
    _filename = log_file_path + time.strftime('%Y%m%d_%H%M%S') + '_'
    _filename += name_of_logger + '.log'
    # Should this be Append ??
    _mode = 'w'
    fileHandler = logging.FileHandler(
        filename = _filename ,
        mode = _mode ,
        )

    # Define the format of the text in the logging file
    _fmt = '%(asctime)s - [%(filename)-20s::%(lineno)4s] - %(message)s'
    formatter = logging.Formatter( fmt = _fmt )
    
    # Apply the format to the files that are written to disk
    fileHandler.setFormatter( fmt = formatter )

    # If console is available , then output and format the text
    if console_output == True :
        # Enable output to the console
        streamHandler = logging.StreamHandler()
        # Format the logging in the console
        streamHandler.setFormatter( fmt = formatter )
        # Set the streamHandler to the logging-class object
        l.addHandler(hdlr = streamHandler )

    # Log events >= this level will be recorded
    l.setLevel( level = logging_level )

    # Set the fileHandler to the logging-class object
    l.addHandler( hdlr = fileHandler )

    # Output the logging-class object
    return l



def edit_log_indent (in_or_out) :
    """
    in_or_out
        type = string
        values = "in" or "out"
    """
    import config
    # Set the size of the indent
    _indent = "    "

    # If the User wants to increase the indent
    if in_or_out == "in" :
        config.log_indent = _indent + config.log_indent
    
    # If the User wants to decrease the indent
    elif in_or_out == "out" :
        if config.log_indent[0:4] != _indent :
            _exit_msg = "Function config.edit_log_indent() attempted to remove"
            _exit_msg += " an indent when none were available."
            sys.exit(_exit_msg)
        else :
            config.log_indent = config.log_indent[4:]
    
    # If an illegal operation was chosen
    else :
        _exit_msg = "Illegal value passed to ~/config.edit_log_indent("
        _exit_msg += "in_or_out). Expected type string with value \"in\" or"
        _exit_msg += "\"out\" but received " + str(in_or_out) + "."
        sys.exit(_exit_msg)

    return



"""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""
""""""   Run Script
"""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

# Define the location of the log file
_log_file_path = "c:\\Users\\egennis\\Documents\\GitRepos\\ReferenceWiki\\"
_log_file_path += "LogFiles\\"

# Make a log for the events
events_log = make_a_logger(
    name_of_logger = 'events_log' ,
    log_file_path = _log_file_path ,
    logging_level = logging.INFO ,
    console_output = True ,
    )

# This Object (string) holds the indent level for the log file
log_indent = ''



#
```

    * "subcalls.py" : 
        * Functions called by main.py
        * Functions called by each other
        * Write messages to logger

```python
"""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""
""""""  Declare Imports 
"""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""



import config




"""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""
""""""  Define Functions
"""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""



def func_100 () :
    # Log the start of this Function
    config.edit_log_indent(   "in"   )
    _log_msg = config.log_indent + "Start func_100"
    config.events_log.info(   _log_msg   )

    # Do something within this Function
    a = 100

    # Call a sub-Function
    func_110()

    # Log the end of this Function
    _log_msg = config.log_indent + "End func_100"
    config.events_log.info(   _log_msg   )
    config.edit_log_indent(   "out"   )

    return



def func_110 () :
    # Log the start of this Function
    config.edit_log_indent(   "in"   )
    _log_msg = config.log_indent + "Start func_110"
    config.events_log.info(   _log_msg   )

    # Do something within this Function
    a = 110

    # Log the end of this Function
    _log_msg = config.log_indent + "End func_110"
    config.events_log.info(   _log_msg   )
    config.edit_log_indent(   "out"   )

    return



def func_200 () :
    # Log the start of this Function
    config.edit_log_indent(   "in"   )
    _log_msg = config.log_indent + "Start func_200"
    config.events_log.info(   _log_msg   )

    # Do something within this Function
    a = 200

    # Call a sub-Function
    func_210()

    # Log the end of this Function
    _log_msg = config.log_indent + "End func_200"
    config.events_log.info(   _log_msg   )
    config.edit_log_indent(   "out"   )

    return



def func_210 () : 
    # Log the start of this Function
    config.edit_log_indent(   "in"   )
    _log_msg = config.log_indent + "Start func_210"
    config.events_log.info(   _log_msg   )

    # Do something within this Function
    a = 210

    # Call a sub-Function
    func_211()

    # Log the end of this Function
    _log_msg = config.log_indent + "End func_210"
    config.events_log.info(   _log_msg   )
    config.edit_log_indent(   "out"   )

    return



def func_211 () :
    # Log the start of this Function
    config.edit_log_indent(   "in"   )
    _log_msg = config.log_indent + "Start func_211"
    config.events_log.info(   _log_msg   )

    # Do something within this Function
    a = 211

    # Log the end of this Function
    _log_msg = config.log_indent + "End func_211"
    config.events_log.info(   _log_msg   )
    config.edit_log_indent(   "out"   )

    return



#
```
    * "main.py"
        * Call Functions in Subcalls.py
        * Send messages to the logger
```python
"""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""
""""""  Declare Imports 
"""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""



import config
import subcalls 



"""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""
""""""  Run Script 
"""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""



if __name__ == "__main__" :
    # Log the beginning of the script
    _log_msg = config.log_indent + "Start main.py"
    config.events_log.info(   _log_msg   )

    
    # Increase indent when calling a sub-function
    subcalls.func_100()
    

    # Increase indent when calling a sub-function
    subcalls.func_200()


    # Log the end of the script
    _log_msg = config.log_indent + "End main.py"
    config.events_log.info(   _log_msg   )


#
```
* Output log file looks like this
```
2023-09-14 16:22:58,156 - [main.py             ::  21] - Start main.py
2023-09-14 16:22:58,156 - [subcalls.py         ::  22] -     Start func_100
2023-09-14 16:22:58,156 - [subcalls.py         ::  43] -         Start func_110
2023-09-14 16:22:58,156 - [subcalls.py         ::  50] -         End func_110
2023-09-14 16:22:58,156 - [subcalls.py         ::  32] -     End func_100
2023-09-14 16:22:58,156 - [subcalls.py         ::  61] -     Start func_200
2023-09-14 16:22:58,156 - [subcalls.py         ::  82] -         Start func_210
2023-09-14 16:22:58,171 - [subcalls.py         :: 103] -             Start func_211
2023-09-14 16:22:58,171 - [subcalls.py         :: 110] -             End func_211
2023-09-14 16:22:58,171 - [subcalls.py         ::  92] -         End func_210
2023-09-14 16:22:58,171 - [subcalls.py         ::  71] -     End func_200
2023-09-14 16:22:58,171 - [main.py             ::  34] - End main.py
```


# Reportlab
* Reportlab is a useful package to generate PDFs
## Tutorial 
```python
"""
Import requirements
"""
import reportlab
import datetime
import pytz
import os

from reportlab import platypus



"""
Define functions
"""
def main() :
    """
    This is a demonstration project to learn how to use reportlab.

    The PDF File will output to the Folder this File is in
    """
    today = datetime.datetime.now(pytz.timezone('US/Eastern'))
    today = str(today.strftime('%Y%m%d_%H%M'))

    #This is the path the file will be output to
    _this_py_file_name = os.path.basename(__file__)
    file_path = os.path.realpath(__file__).split(_this_py_file_name)[0]
    
    #This is the name of the PDF file
    file_name = file_path + 'test_report_' + today + '.pdf'
    
    #Get the data we will publish in the PDF
    raw_data = get_data()
    
    #Put the data into a class which reportlab can understand
    data_for_report = platypus.Table(   raw_data   )
    
    #Define the formatting of the PDF
    data_for_report = pretty_pdf(
        data_for_report = data_for_report ,
        raw_data = raw_data ,
        )
    
    #This object is the report
    pdf = platypus.SimpleDocTemplate(file_name,
                                     pagesize = reportlab.lib.pagesizes.letter)
        
    #Write the pdf file to disk using the data_for_report object as the data
    pdf.build([data_for_report])
    
    return

def get_data() :
    dtable = [
              ['1,1', '1,2', '1,3', '1,4'],
              ['2,1', '2,2', '2,3', '2,4'],
              ['3,1', '3,2', '3,3', '3,4'],
              ['4,1', '4,2', '4,3', '4,4'],
              ]
    return dtable

def pretty_pdf(data_for_report, raw_data) :
    #First, define the general formatting of the table
    _style = platypus.TableStyle([
                                 ('TEXTCOLOR',      (0,0),  (-1,0),         reportlab.lib.colors.whitesmoke     ),
                                 ('ALIGN',          (0,0),  (-1,-1),        'CENTER'                            ),
                                 ('BOTTOMPADDING',  (0,0),  (-1,-1),    12                                      ),
                                 ('FONTNAME',       (0,0),  (-1,-1),        'Courier-Bold'                      ),
                                 ('FONTSIZE',       (0,0),  (-1,-1),    14                                      ),
                                 ('BOX',            (0,0),  (-1,-1),    2,  reportlab.lib.colors.black          ),
                                 ('LINEBEFORE',     (2,1),  (2,-1),     2,  reportlab.lib.colors.red            ),
                                 ('LINEAFTER',      (0,1),  (2,-1),     2,  reportlab.lib.colors.red            ),
                                 ('GRID',           (0,1),  (-1,-1),    2,  reportlab.lib.colors.black          ),
                                 ])
    data_for_report.setStyle(_style)
    #Second, we want the first row (column names) to be blue
    _style = platypus.TableStyle([
                                 ('BACKGROUND', (0,0), (-1,0), reportlab.lib.colors.blueviolet),
                                 ])
    data_for_report.setStyle(_style)
    #Third, we want the all the other rows (data) to be alternating colors
    _bc_one = reportlab.lib.colors.beige
    _bc_two = reportlab.lib.colors.burlywood
    for _i in  range(1,len(raw_data)) :
        if _i % 2 == 0:
            _style = platypus.TableStyle([('BACKGROUND', (0,_i), (-1,_i), _bc_one)])
        else :
            _style = platypus.TableStyle([('BACKGROUND', (0,_i), (-1,_i), _bc_two)])
        data_for_report.setStyle(_style)
    
    return data_for_report



"""
Run pipeline
"""
if __name__ == '__main__' :
    main()

```
## Page Numbers (needs integration)
```python
"""
Import requirements
"""
import reportlab
import sys
import os

import pandas as pd

from reportlab import platypus
from reportlab.pdfgen import canvas
from reportlab.lib.units import mm
from reportlab.platypus import PageBreak

sys.path.append(os.path.realpath(__file__).split('modules')[0] + 'modules/etl_modules/')
sys.path.append(os.path.realpath(__file__).split('modules')[0] + 'modules/shared_modules/')
sys.path.append(os.path.realpath(__file__))

import sql_general
import make_db_dict
import add_features



'''
Define Functions
'''
def publish_report(db_dict, list_of_flowables, document_name) :
    """
    -This function takes the list containing the flowable objects (a class in 
     the platypus module) after it has been completed, converts it into a
     document, adds page numbers, and writes the PDF to disk.
    
    Inputs :
        -db_dict :
            -Please see the documentation of the function
             ../modules/shared_modules/make_db_dict.make_db_dict().
        -list_of_flowables :
            -Expected type : list whose elements are flowables.
            -Flowables are a special type of object from the platypus and 
             reportlab modules.  Flowables are the types of objects which are
             understood by the .build() method.  For more information please
             see the documentation for reportlab and platypus.
        -document_name :
            -Expected type : str.
            -This is the complete filepath (including the name of the file and
             the file extension) of the PDF file.
    
    Outputs :
        -No obejcts are output to memory.
        -The PDF file is written to disk.
    """
    #Get the page orientation
    page_orientation = db_dict['features']['report orientation']

    #This object will become the pdf
    pdf_object = platypus.SimpleDocTemplate(
        document_name ,
        pagesize = page_orientation ,
        topMargin = 20 ,
        )

    #This class is used for page numbers
    #       Source http://code.activestate.com/recipes/576832/
    class FlexibleNumberedCanvas(canvas.Canvas):
        def __init__(self, *args, **kwargs):
            canvas.Canvas.__init__(self, *args, **kwargs)
            self._saved_page_states = []
    
        def showPage(self):
            self._saved_page_states.append(dict(self.__dict__))
            self._startPage()
    
        def save(self):
            """add page info to each page (page x of y)"""
            num_pages = len(self._saved_page_states)
            for state in self._saved_page_states:
                self.__dict__.update(state)
                self.draw_page_number(num_pages)
                canvas.Canvas.showPage(self)
            canvas.Canvas.save(self)
        def draw_page_number(self, page_count):
            _location = int(db_dict['features']['report width']*0.55)
            self.setFont("Helvetica", 10)
            self.drawCentredString(_location, 15*mm,
                "Page %d of %d" % (self._pageNumber, page_count))
    
    #Publish the report
    pdf_object.build(flowables = list_of_flowables,
                     canvasmaker = FlexibleNumberedCanvas)
    
    return

```



# Py File
```python
# -*- coding: utf-8 -*-
"""
Created on Fri Mar  8 19:05:01 2019

@author: egennis
"""

import requests
import pandas as pd
from bs4 import BeautifulSoup as bs
import numpy as np
import time
from fuzzywuzzy import fuzz
from fuzzywuzzy import process
import re 
import requests
import pickle
import itertools
from random import randint
import math

#Allow cronjob
#!<path to python interpreter>
# and type "chmod a+x /path/to/py/being/executed.py" in the terminal
https://crontab.guru/

#List comprehension
list1 = [operation for item in iterable]     #You can add if conditions after the iterable
        #You can iterate across 'for things in list' or whatever, instead of typing in a single input
# =============================================================================
# How List Comprehensions translate
# =============================================================================
#             l a b c d e f
#             ↓ ↓ ↓ ↓ ↓ ↓ ↓
# In [1]: l = [ [ [ [ [ [ 1 ] ] ] ] ] ]
# In [2]: for a in l:
#    ...:     for b in a:
#    ...:         for c in b:
#    ...:             for d in c:
#    ...:                 for e in d:
#    ...:                     for f in e:
#    ...:                         print(float(f))
#
# In [3]: [float(f)
#          for a in l
#    ...:     for b in a
#    ...:         for c in b
#    ...:             for d in c
#    ...:                 for e in d
#    ...:                     for f in e]
#
# =============================================================================

#This scans the items in col1 in df1, finds the item in col2 of df2, and adds the whole row from df2 to df1
    #if the item is not found in df2 then the item is added to a list
not_Found_List = []
df1 = pd.DataFrame()
for item in df1['col1'] :
    tempframe = df2[[str(item) in x for x in df2['col2']]]
    if tempframe.empty == True :
        not_Found_List.append(str(item))
    else :
        df1 = df1.append(tempframe)
    del(tempframe)
    del(item)

#Find rows in a dataframe which meet a criteria via the index
df1 = pd.DataFrame({'a':[1, 2, 1], 'b':[9,8,7]})
df1.iloc[list(np.flatnonzero(df1['a'] == 1))]

#Another method (maybe better for longer data sets)
df2['col2'].isin([str(x) for x in df1['col1']])

#Dictionary Comprehension
dict1 = {ok: {ik: myfunc(iv) for ik, iv in ov.items()} for ok, ov in od.items()}

#Search the rows in df1 for something and return a list of indexes containing that string (might not include index = 0)
df1_index = np.flatnonzero(df1[col1] == something)

#Combining information from two DataFrames containing matching objects
for i in range(len(df1)) :
    target_Object = df1['col1'].iloc[i]
    #Find the row in df2 containing target_Object and extract its row index
    df2_index = np.flatnonzero(df2['col2'] == target_Object)[0]
    #Use df2_index to get the cell's value out of df2
    Mapped_Object = str(df2['col2'].iloc[int(df2_index)])

#This creates an empty DataFrame with named columns and pre-determined data types
def Builder(Columns, DataTypes) :
    assert len(Columns) == len(DataTypes)
    output_frame = pd.DataFrame(index = None)
    for name,types in zip(['list', 'of', 'columns'], [str, list, float]) :
        output_frame[name] = pd.Series(types)
    return output_frame

#Beautiful Soup
big_page = bs(requests.get('https://www.google.com').content, 'html.parser')
print(big_page.prettify())

#Search more generically in Beautiful Soup
soup = BeautifulSoup(html)
results = soup.findAll("td", {"valign" : "top"})  #Need to play with this one

#Flatten a list
flat_list = [item for sublist in flat_list for item in sublist]
flat_list = []
for sublist in l:
    for item in sublist:
        flat_list.append(item)

#Check the length of entries in a list
from collections import Counter
Counter(map(len, list1))
Counter(map(len, df1['col1'].tolist()))

#Saving a dictionary to a Pickle file
f = open('Path/Name.pkl', 'wb')
pickle.dump(dict1,f)

#Importing a Pickle file
testimport = pickle.load(open('Path/Name.pkl', 'rb'))

#Find the keys in a dictionary which have some value
dict1 = {'a': {'eta': 'zeta', 'theta': 'lambda', 'mu': True}, 'b': ['one', 'zeta'], 'c': 'three'}
list(dict1['a'].keys())[list(dict1['*'].values()).index('zeta')]

#Remove HTML from text
def remove_tags(text):
    TAG_RE = re.compile(r'<[^>]+>')
    return TAG_RE.sub(' ', text)
    
#changing text from UTF-8 to ISO-8859-1 when saving Dataframe as CSV
df1['col1'] = df1['col1'].map(lambda x: x.encode('unicode-escape').decode('utf-8'))
    
#Find rows in df1 which have null value
df1[df1['col1'].isnull()]

#building and combining dictionaries
d1 = {'a':1, 'b':2}
d2 = {'c':3, 'd':4}
combine_Dict = {**d1, **d2}
only_Keys = {*d1, *d2}

#Split a string upon multiple parameters using regular expressions
test = 'testatest'
delimiters = 'a', 'e'
poly_split_upon = '|'.join(map(re.escape, delimiters))
test_end = re.split(poly_split_upon, test) ; test_end

#Replace a string upon multiple parameters using regular expressions
list_of_replace1 = ['\\b'+x+'\\b' for x in ['in', 'at', 'of', 'unspecified', 'specified']]
poly_sub_1 = '|'.join(poly_sub_1)
list_of_replace2 = ['(', ')', '~', ',', ':', ';', '%', '[', ']']
poly_sub_2 = '|'.join(map(re.escape, list_of_replace2))
string_of_interest = re.sub(poly_sub_1, '', string_of_interest, flags = re.I)
string_of_interest = re.sub(poly_sub_2, '', string_of_interest, flags = re.I)
string_of_interest = ' '.join([x for x in string_of_interest.split(' ') if not x.isdigit()])

#Play a sound when a line of code completes
import winsound
duration = 1000  # milliseconds
freq = 880  # Hz
winsound.Beep(freq, duration)

#Split a dataframe into smaller dataframes
number_of_splits = 8
df1 = pd.read_csv('path/name.csv', dtype = str)
unique_col1 = df1.copy().drop_duplicates('col1').reset_index()
split_df = pd.DataFrame(columns = df1.columns)
for i in range(len(unique_col1)) :
    first_cell = unique_col1['index'].iloc[i]
    try :
        last_cell = unique_col1['index'].iloc[i+1]
        split_df = split_df.append(df1.iloc[first_cell:last_cell])
    except :
        split_df = split_df.append(df1.iloc[first_cell:])
        split_df.to_csv('dump/name.csv', index = True, index_label = 'old index')
    if len(split_df) > math.ceil(len(df1)/number_of_splits/100)*100 :
        split_df.to_csv('dump/name.csv', index = True, index_label = 'old index')
        split_df = pd.DataFrame(columns = df1.columns)
        
#Progress bar for functions iterating across large iterators
#These 4 lines come at the start of the function
counter = 0
multiplier = 0
interval = int(round(len(df1)/2))
start = time.time()
#This comes at the end of the loop
counter = counter + 1
#This is the progress bar
if counter == interval :
    runtime = (time.time() - start)/60
    multiplier = multiplier + 1
    print('Completed ' + str(round(counter*multiplier/len(df1)*100),2) + '% in ' + str(round(runtime,2)) + ' minutes.')
    counter = 0

#Multi-threading
from multiprocessing import Pool
    #Check the docs
    #run > Configuration per file > execute in an external system console

#Pandas options to print more or less things
pd.set_option('display.max_rows', 500)
pd.set_option('display.max_columns', 500)
pd.set_option('display.width', 1000)

#Convert non-numerical data in a DataFrame to unique numerical identifiers
def handle_non_numerical_data(df1) :
    #Get the columns into an ndarray 
    columns = df.columns.values
    #For each column
    for column in columns :
        #Define a dictionary
        text_digit_vals = {}
        #This function will append whatever to our dictionary
        def convert_to_int(val) :
            return text_digit_vals[val]
        #Only convert things which are not numbers
        if df[column].dtype != np.int64 and df[column].dtype != np.float64 :
            #Get every item in the column
            column_contents = df[column].values.tolist()
            #Get the unique items in the column
            unique_elements = set(column_contents)
            x = 0
            #For each unique thing in the column
            for unique in unique_elements :
                #Add the unique thing to the dictionary and assign a unique numeric encoder
                    #to that unique thing
                if unique not in text_digit_vals :
                    text_digit_vals[unique] = x
                    x += 1
            #Use the function convert_to_int using the dictionary of unique items and their
                #unique encoders to encode the column of the dataframe into unique numerics
            df[column] = list(map(convert_to_int, df[column]))
    return df

#Use a for loop to assign variables.  Sometimes they don't all show up in the Variable Explorer.
for machine in ['CNB', 'MNB', 'GNB', 'BNB', 'SGDC', 'LogReg', 'SupVec', 'LinVec', 'NuVec']:
    globals()[machine] = 'test'
    
#Convert a list to a series and then check if the elements are in a dictionary's keys
pd.Series(list1).isin(dict1.keys()).value_counts()

#Quickly converting dataframes and dictionaries
dict1 = df1.to_dict(orient = '') 
    #                                       "cell21" = row 2 & column 1
    #dict       {col1:{index1:cell11, index2:cell21}, col2:{index1:cell12, index2:cel22}}
    #list       {col1:[cell11, cell21], col2:[cell12, cell22]}
    #series     {col1:pd.Series(col1 cells), col2:pd.Series(col2 cells)}
    #split      {'columns':[col1, col2], 'data':[[cell11, cell21], [cell12, cell22]], 'index':[index1, index2]}
    #records    [        {col1:cell11, col2:cell12}, {col1:cell21, col2:cell22}        ]
    #index      {index1:{col1:cel11, col2:cell12}, index2:{col1:cell21, col2:cell22}}
    #
    #
    #Fastest way to convert two columns into a dict:
    #   df.to_dict(orient = 'split')
    #   df = {df['data'][_i][0]:df['data'][_i][1] for _i in df['index']}
    #
    #   or maybe
    #
    #   df = pd.Series(data = df.column_for_values.values, index = df.column_for_keys).to_dict()
    #
df1 = pd.DataFrame.from_dict(data = dict1, orient = '', dtype = None, columns = [])
    #Because the key was moved to the index you might want to use reset_index()    
    #Orient is either 'index' or 'columns'
        #'index' turns the keys into rows with the columns being sequential integers
            #If there are sub-keys, then they become the column names
        #'columns' turns the keys into columns with the row-index being sequential integers
            #If there are sub-keys, then they become the row-indexes
    #dtype = None will infer the datatype
    #columns only works if orient = 'index'
    
    



#Take words as inputs and create an array of counts of unique words
import pandas as pd
from sklearn.feature_extraction.text import TfidfTransformer
from sklearn.feature_extraction.text import CountVectorizer
vectorizer = CountVectorizer()
corpus = ['Text of first document.',
          'Text of the second document made longer the.',
          'Number three.',
          'This is number four.',]
X = vectorizer.fit_transform(corpus)
vectorizer.get_feature_names()
counts = X.toarray()
vectorizer.transform(['A new document.']).toarray()
transformer = TfidfTransformer(smooth_idf=False)
tfidf = transformer.fit_transform(counts)
tfidf.toarray()

#Fuzzy-Wuzzy
from fuzzywuzzy import fuzz
from fuzzywuzzy import process
#The basics of fuzz
fuzz.ratio('NEW YORK METS', 'new york yankees')   #14
fuzz.ratio('new york mets', 'new york yankees')   #76
fuzz.ratio('yankees', 'new york yankees')   #61
fuzz.ratio('yankees', 'rk yank')    #57
fuzz.ratio('yankees', 'k yanke')    #71
fuzz.ratio('yankees', 'yankees')    #100
fuzz.partial_ratio('yankees', 'new york yankees')   #100
fuzz.partial_ratio('new york mets', 'new york yankees')   #69
#Two additional methods: 'token sort' and 'token set'
    #'token' refers to tokenizing
    #'sort' refers to sorting the tokens alphabetically then rejoining into one string
    #'set' creates a set of the tokens, then does fuzz.ratio() on a string being (all permutations of the below)
        #[sorted matching tokens]+[sorted different tokens]
fuzz.token_sort_ratio("New York Mets vs Atlanta Braves", "Atlanta Braves vs New York Mets") #100
fuzz.token_sort_ratio("New York Mets", "Atlanta Braves vs New York Mets")   #59
fuzz.token_sort_ratio("New York Mets", "New York Yankees")  #55
fuzz.token_set_ratio("New York Mets", "New York Yankees") #76
fuzz.token_set_ratio("Yankees", "New York Yankees") #100
fuzz.token_set_ratio("mariners vs angels", "los angeles angels of anaheim at seattle mariners") #91
#The basics of process
query = 'geeks for geeks'
choices = ['geek for geek', 'geek geek', 'g. for geeks']  
    #Get a list of matches ordered by score, default limit to 5 
process.extract(query, choices, limit = 3)     #[('g. for geeks', 95), ('geek for geek', 93), ('geeks geek', 86)]
    #Get only the top match
process.extractOne(query, choices)  #('geeks geeks', 95) 

#Numbers and words
int_word = { 0 : 'zero', 1 : 'one', 2 : 'two', 3 : 'three', 4 : 'four', 5 : 'five',
            6 : 'six', 7 : 'seven', 8 : 'eight', 9 : 'nine', 10 : 'ten',
            11 : 'eleven', 12 : 'twelve', 13 : 'thirteen', 14 : 'fourteen',
            15 : 'fifteen', 16 : 'sixteen', 17 : 'seventeen', 18 : 'eighteen',
            19 : 'nineteen', 20 : 'twenty', 30 : 'thirty', 40 : 'forty', 
            50 : 'fifty', 60 : 'sixty', 70 : 'seventy', 80 : 'eighty', 90 : 'ninety' }
num_word = {'0': 'zero', '1': 'one', '2': 'two', '3': 'three', '4': 'four', '5': 'five',
            '6': 'six', '7': 'seven', '8': 'eight', '9': 'nine', '10': 'ten',
            '11': 'eleven', '12': 'twelve', '13': 'thirteen', '14': 'fourteen',
            '15': 'fifteen', '16': 'sixteen', '17': 'seventeen', '18': 'eighteen',
            '19': 'nineteen', '20': 'twenty', '30': 'thirty', '40': 'forty', '50': 'fifty',
            '60': 'sixty', '70': 'seventy', '80': 'eighty', '90': 'ninety'}
word_num = {'zero': '0', 'one': '1', 'two': '2', 'three': '3', 'four': '4', 'five': '5',
            'six': '6', 'seven': '7', 'eight': '8', 'nine': '9', 'ten': '10', 'eleven': '11',
            'twelve': '12', 'thirteen': '13', 'fourteen': '14', 'fifteen': '15', 'sixteen': '16',
            'seventeen': '17', 'eighteen': '18', 'nineteen': '19', 'twenty': '20', 'thirty': '30',
             'forty': '40', 'fifty': '50', 'sixty': '60', 'seventy': '70', 'eighty': '80', 'ninety': '90'}

#Get the filepath of a .py you are running
    #In order for this to run you MUSt execute the entire script using the green arrow in the toolbar
import os
test = os.path.realpath(__file__)
print(test)

#Find all files in a directory containing something in their name
import glob
list_of_filepaths = sorted(glob.glob(directory + '*.jpg', recursive=True))

#Check whether a file exists
os.path.isfile(string_filepath_and_name_and_extension)

#Find where Python is installed
import os
import sys
os.path.dirname(sys.executable)

#Create a directory if it doesn't already exist
os.makedirs(os.path.dirname(directory), exist_ok = True)

#defaultdict constructor for values being dicts which are also defaultdict
from collections import defaultdict
defaultdict1 = defaultdict(lambda: defaultdict(int))

#How to encrypt credentials & protect them from a git repo
'''
1. Make a new file containing the below (add a password to password_cr_app)
                    
                    import base64
                    import os
                    
                    from cryptography.hazmat.backends import default_backend
                    from cryptography.hazmat.primitives import hashes
                    from cryptography.hazmat.primitives.kdf.pbkdf2 import PBKDF2HMAC
                    from cryptography.fernet import Fernet
                    
                    
                    
                    _filepath = os.path.realpath(__file__).replace('\\', '/')
                    _path = os.path.dirname(_filepath) + '/'
                    #This "password" is unimportant, this was used in the Client Web-App project
                    password_cr_app = 
                    password = password_cr_app.encode()
                    #This ifle is used to store the key
                    key_file = _path + 'key.key'
                    #This is the file you, the user, writes your U/N & P/Ws in
                    input_file = _path + 'app.local.config'
                    #This is the encrypted file output by this script
                    output_file = input_file + '.encrypted'
                    
                    
                    
                    #Use object "password" and object "salt" to generate an encrypted key
                    salt = os.urandom(16)
                    kdf = PBKDF2HMAC(
                    	algorithm=hashes.SHA256(),
                    	length=32,
                    	salt=salt,
                    	iterations=100000,
                    	backend=default_backend()
                    	)
                    key = base64.urlsafe_b64encode(kdf.derive(password))
                    key = str(key).split"'")[1]
                    #Store the encrypted key in a file where this script is located
                    with open(key_file, 'w') as f :
                        f.write(str(key))
                    #Read the U/Ns & P/Ws you, the user, wrote in input_file
                    with open(input_file, 'rb') as f:
                    	data = f.read()
                    #Generate a fernet key
                    fernet = Fernet(key)
                    #Encrypt the data
                    encrypted = fernet.encrypt(data)
                    #Write the encrypted file to disk
                    with open(output_file, 'wb') as f:
                    	f.write(encrypted)

    1.1. Hide this file from your git repo
2. Add credentials to a text file (here it is named 'app.local.config')
    2.1. For example, each set of credentials can look like this :
        
                    [TITLE_OF_CREDENTIALS]
                    USER = myusername
                    PASSWORD = mypassword
                    DB = nameofdatabase
                    HOST = ip.addr.of.database
    
    2.2. Hide this file from your git repo
3. Run this script, it will produce an encrypted file (for example, 'app.local.config.encrypted')
    3.1. Hide all the files from your git repo
4. Make a new file (for example, 'users.py') to access and interpret the encrypted credentials
    4.1. Update the value of the object 'key' in the below function using the contents of the file 'key.key' made in 3.1

                    import configparser
                    import io
                    import os
                    
                    from cryptography.fernet import Fernet
                    
                    def get_user_credentials():
                        #return : config_data => a config object with all decoded configuration
                        key = 'PiZZaHuT'
                        # read encrypted config file
                        input_file = os.path.realpath(__file__).split('users.py')[0] + 'app.local.config.encrypted' # config for Ubuntu test
                        with open(input_file, 'rb') as f:
                            data = f.read()
                        # use key to decrypt config file as a String
                        fernet = Fernet(key)
                        encrypted = fernet.decrypt(data).decode()
                        # convert this config string as a config object
                        # to make sure we can access config variable by using variable's name
                        buf = io.StringIO(encrypted)
                        config_data = configparser.ConfigParser()
                        config_data.read_file(buf)
                        return config_data
                    
    4.3. Hide this file from your git repo
5. Write a function for your project which will import the users.py module and call the function get_user_credentials()
    5.1. For example, the below
    
                    def database_connect_info(target) :
                        import users 
                        configcred = users.get_user_credentials()
                    #FIND THE _title AND NAME OF THE DATABASE
                        if target == 'CRED1' :
                            #This is the text in brackets in app.local.config
                            _title = 'TITLE_OF_CREDENTIALS'
                        #If we get an unknown value of 'target'
                        else :
                            sys.exit('Unexpected input for sql_general.database_connect_info(target), got ' + target)
                    #GET IP ADDRESS, USERNAME, AND PASSWORD
                        _d = configcred.get(_title, 'DB')
                        _h = configcred.get(_title, 'HOST')
                        _u = configcred.get(_title, 'USER')
                        _p = configcred.get(_title, 'PASSWORD')
                        return (_h, _d, _u, _p)

    5.2. You do not have to hide this module from your git repo
'''
  
# Vectorizing code for Pandas dataframes
# https://engineering.upside.com/a-beginners-guide-to-optimizing-pandas-code-for-speed-c09ef2c6a4d6

```