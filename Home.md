Documenting the steps used for the pulshe project - We will extract information from CDR, SHE and Totara.

# Code:
1. python3
2. Runs in virtual environment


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