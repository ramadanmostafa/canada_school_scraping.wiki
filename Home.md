Welcome to the canada_school_scraping wiki!
Overview	
Write a series of Python scripts to scrape school data from the web.	
	
Details	
Scrape all the schools (elementary, high, other) listed on the websites of the school boards listed on the "toronto" and "montreal" tabs of this spreadsheet.	
Write one Python script per school board. Use Python 2.7.X and the requests and BeautifulSoup (bs4) libraries.	
	
Output	
One tab-separated value file should be output for each school board.	
The following fields should be scraped for each school in the school board. Two full examples are given on the "output_format" tab of this spreadsheet.	
	
name	The school name
street_address	
city	
province	
postal_code	
phone_number	
school_url	The URL of the school, not the school board
grades	Which grades are offered at this school? "K" = kindergarten. Note that in Quebec, grades 7 - 11 correspond to Secondaire 1 - 5.
language	"en" = English, "fr" = French
type	"private" or "public"
school_board	
	
If a field is unavailable for a particular school, leave it blank in the output file.	
	