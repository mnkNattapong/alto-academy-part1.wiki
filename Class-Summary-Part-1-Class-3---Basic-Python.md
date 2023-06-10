# Here is the summary for Part 1 Class 3 of Alto AIoT Academy
## AIoT Academy Part 1 Class 3 - Basic Python
- Python เป็น programming language หนึ่งที่มีความนิยมสูงเพราะเป็นภาษาที่อ่านง่าย มองทุกอย่างเป็น object หลายบริษัทใช้ Python ในการทำงาน
- เราสามารถเขียน python ได้ใน IDE เช่น 
    - Pycharm
    - Spyder
    - PyDev
    - Sublime
    - Visual Studio Code
    - Google Colab ใช้ GPU ของ google ได้ (free + แรงมาก)
- พี่ Mc มี cheat sheet ให้สำหรับคำสั่งต่าง ๆ ที่ใช้ในการทำงาน
    - Types and Values
    - Python Control Flows
    - Function and Class
    - Structured Data and Use Cases
    - Exception Management
    - String Functions
    - Files and I/O Handling
- ในการทำงาน เราควรมี virtual environment สำหรับ project นั้นโดยเฉพาะ ซึ่งจะเก็บไว้อยู่ใน requirement.txt ซึ่งแต่ละ project ควรมีการ clean code เพื่อให้เพื่อนร่วมงานสามารถเข้าใจ code ได้ อ่านได้อย่างเข้าใจเลยโดยไม่ต้องใช้ความคิดมาก (Readable, Maintainable, Extendable) 
- Virtual environment สามารถติดตั้งได้ผ่าน terminal  
- PEP8, Zen for Python เป็น norm ที่ทำให้งานทำงานสะดวกมากขึ้น
- ในปัจจุบันมี Generative AI tools ที่ช่วยให้เขียน python ได้ง่ายขึ้น รวดเร็วขึ้น สิ่งสำคัญที่ต้องมีคือ logic ยกตัวอย่าง AI tools เช่น ChatGPT, Github Copilot, GitLab
- รวมถึงมี community เพื่อช่วยเหลือสำหรับปัญหาที่เคยเกิดขึ้นมาแล้ว หรือว่าจะเปิดหัวข้อใหม่เลยก็ได้ เช่น Stackoverflow, Github - issue
- มีแหล่งเรียนรู้ให้สำหรับการเป็น python expert เช่น Github - explore, Roadmap.sh, Leetcode, Youtube : sender, Youtube : freecodecamp
- สำหรับงานที่เกี่ยวกับ IoT ที่เราใช้ python ในการทำงานจะเป็นการรับข้อมูลจาก sensor หรือ API จาก historical data เพื่อนำมาใช้เป็น agent ในการทำให้เกิดประโยชน์ต่าง ๆ
- Python Lab ที่ได้ทำวันนี้คือการใช้ access token ในการดึงข้อมูลของสภาพอากาศของสถานที่ที่สนใจ แล้วส่งเป็น Line Notify ในแต่ละ condition ที่สนใจ
    - มีการเรียนรู้ในการใช้ access token
    - การใช้ config.json เพื่อให้ง่ายต่อ scalability ไม่ต้องไปแก้ที่ตัว code
    - เราควรมี flow step-by-step การทำงานของเราว่าจะทำอะไรบ้างเป็น overview แล้วค่อย execute ไปทีละ step
- Anaconda เป็น Navigator หนึ่งหรือ virtual environment ที่ค่อนข้างครบถ้วนสำหรับ library ที่จำเป็น

**การสร้าง virtual environment ใหม่ใน terminal สามารถทำได้ดังนี้**
1. เปิด terminal
2. สังเกตที่ทางด้านขวาว่าใช้ env อะไรอยู่
    * base: anaconda env
    * others: zbash สำหรับ termin
3. สร้าง terminal ใหม่ใช้ command
       " python3 -m venv env "
       จะมี channel env โผล่ขึ้นมา
4. activate environment ใช้ command
       " source env/bin/activate "
deactivate: ยกเลิกการใช้ virtual environment
pip3 list: ดูว่ามี libs อะไรบ้าง 
pip3 —version: check version ของ python

**การสร้าง virtual environment ด้วย Anaconda Base สามารถทำได้ดังนี้**
1. สร้าง environment ชื่อ altoeat “ conda create --name altoeat “
2. เช็ค env ที่เรามี “ conda env list “
3. activate conda env “ conda activate altoeat “
ลบ env ได้ = conda env remove --name env
เช็ค library ของ env ที่ใช้อยู่ = pip freeze

