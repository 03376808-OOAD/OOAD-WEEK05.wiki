# Aggregation vs Composition
  ทั้ง Aggregation และ Composition ต่างก็แสดงให้เห็นว่าวัตถุหนึ่งๆ ประกอบด้วยวัตถุอื่น แล้วทั้งสองอย่าง แตกต่างกันอย่างไร

เราสามารถพิจารณาได้จากการคงอยู่ของวัตถุย่อย หลังจากที่วัตถุใหญ่ถูกทำลาย

Aggregation |  Composition
----------- | ------------
รถ -> ล้อยาง | ร่างกาย -> สมอง
วัตถุล้อยาง สามารถถอดออกจาก วัตถุ รถยนต์ ได้ <br>ถึงแม้ว่าภายหลังจะมีการทำลายวัตถุรถยนต์ <br>แต่ล้อยางก็ยังคงอยู่ สามารถนำไปใช้กับ รถยนต์คันอื่น| วัตถุสมอง เป็นส่วนหนึ่งของ วัตถุร่างกาย แต่ไม่สามารถถอดเก็บไว้ <br> เพื่อนำไปใช้กับร่างกายอื่นๆ ได้  





##  ตัวอย่าง Aggregation


เราสามารถถอดล้อยางออกจากรถ แล้วไปติดตั้งที่รถคันอื่น  สามารถThe Tires can be taken off of the Car object and installed on a different one. Also, if the car gets totaled, the tires do not necessarily have to be destroyed.

Composition

Body -> Blood Cell

When the Body object is destroyed the BloodCells get destroyed with it.
