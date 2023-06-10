# Here is the summary for Part 1 Class 5 of Alto AIoT Academy
## AIoT Academy Part 1 Class 5 - Intermediate Python

### Calling API working with JSON, Making HTTP calls, Processing event-based data 
- APIs คือ protocols สำหรับการสร้างและเชื่อมต่อกันของ application
- API ย่อมาจาก Application Program Interface
- ปกติแล้ว API ดึงข้อมูลอยู่ในรูป json format (แต่ก็เป็นในรูปอื่นได้ เช่น xml)
- API ทำให้ software 2 โปรแกรมคุยกันได้
- เรา code ใน vscode ด้วย python แล้วใช้ postman ในการจัดการกับ API สำหรับ function ต่าง ๆ 
    - Function ที่สำคัญใน json() มีดังนี้
        - json.dump() = เปลี่ยน dict เป็น json string format
        - json.loads() = เปลี่ยน json string กลับไปเป็น dict
- ในการเขียน python สำหรับจะใช้ request ต่าง ๆ ของ API จะใช้ Flask ในการสร้าง route แต่ละ route
- Request ที่ใช้จะมี GET, POST, PUT, DELETE โดยเรียกใช้ด้วย request.method == ‘...’
    - GET = เรียกดู
    - POST = สร้างรายการ
    - PUT = แทนที่, เปลี่ยนรายการด้วยการวางทับ
    - DELETE = ลบรายการ
- การเก็บข้อมูลจะเก็บใน database ด้วย SQL โดยใช้ DBeaver ในการเรียกดู (แต่วันนี้ใช้ extension SQLiteใน vscode แทน โดยต้องใช้ python ในการเชื่อม request กับ database)

### Web Scraping with Beautiful Soup, Scrapy, Selenium 
- เสมือนเป็นการโด้ข้อมูลของเว็ปมา เลือกหาข้อมูลที่ต้องการโดย inspection แล้วไล่จี้ ๆ หรือว่า refresh แล้วดูที่ network ว่ามีการไปเรียกฐานข้อมูลมาจากไหน
- ใช้ library beautiful soup และ html.parser หรือ lxml ในการเปลี่ยนที่รายการที่เรา inspect มาให้เป็น text ที่ต้องการ url = 'http://quotes.toscrape.com/'           response = requests.get(url)                 soup = BeautifulSoup(response.text, 'html.parser') 
- ใช้ soup.find() หรือ soup.find_all() หาข้อมูลที่ต้องการ
- เราเอาข้อมูลที่ต้องการมาเก็บเป็น list of dict หรือว่าเป็น DataFrame โดยใช้ pandas ได้
- เราสามารถ Automate fill ได้ด้วย Selenium
- เรามีเว็ปที่ต้องการจะเติม เรามีข้อมูล ไปหาช่องที่ต้องการด้วย inspection แล้วการ XPATH (ในที่นี้ใช้ driver เพราะจะเติมด้วย chromedriver) ยกตัวอย่างเช่น 
- ใช้ chromeDriver driver = webdriver.Chrome('chromedriver',options=options) driver.get("https://phptravels.com/demo/")
- มีข้อมูลดังนี้ info = { "first_name": "John", "last_name": "Wick", "business_name": "AltoTech", "email": "john.w@altotech.ai" }
- ไปหาช่องที่จะเติม first name first_name = driver.find_element(By.XPATH, '//*[@id="content"]/section[1]/div/div/div[2]/div/div/div/div/div/div/div/div[1]/input[1]')
- เติมข้อมูล first_name.send_keys(info["first_name"])
- หรือว่าจะใช้ BeautifulSoup ด้วยก็ได้ soup = BeautifulSoup(driver.page_source, 'lxml') eq = soup.find('h2', class_='cw mw100', style='margin-top:10px') answer.send_keys(solve(eq.text))
- หาปุ่มส่ง submit_button = driver.find_element(By.XPATH, '//*[@id="demo"]')
- คลิกส่ง submit_button.click()
