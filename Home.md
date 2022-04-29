Documenting the steps used for the pulshe project - We will extract information from CDR, SHE and Totara.

# Code:
1. python3
2. Runs in virtual environment
3. Packages installed in the virtual environment
    + requests - For downloading files from web server
    + pandas - Working with spreadsheets
    + openpyxl - Opening .xlsx and .xlsm spreadsheets
    + xlrd - Opening .xls spreadsheet

# CDR:
1. Data is available using rest interface from within RAL domain
    + Look at code for the URL from which the data is downloaded
2. Data is assumed to have the up-to-date list of people we are concerned with
3. Excel file has one sheet named "SearchResults"
4. Each person has at least the following attributes:
    + Email - considered the unique identifier of the person
    + Title
    + Forename
    + Initials
    + Surname
5. Only the first occurrence of the person in the spreadsheet will be used. Uniqueness is determined by email ID
    + Check the code for errors checked for
6. Note - email is not available in SHE / Totara spreadsheets. So, for now "Forname Surname" is used as unique identifier.
    + This can be switched within the code, but may need fixing in a few places.

# SHE.
1. Data comes as a spreadsheet from Maurits Van Grinten
2. Data scraped using pandas + xlrd
3. Use dateutil.parser to make sure that the dates are correctly saved.

# Totara.
1. Data comes as csv file from lmsweb (downloading as excel hangs the system!)
2. Scraped using pandas
3. 3. Use dateutil.parser to make sure that the trainings are correctly updated - make sure only the status from the latest date is saved.

