# To Do List
* Reportlab Page Numbers is unintegrated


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