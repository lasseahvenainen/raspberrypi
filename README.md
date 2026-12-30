# raspberrypi



https://www.waveshare.com/wiki/RPi_Relay_Board


sudo apt update
sudo apt install python3-gpiozero python3-lgpio



nano relay_test.py

from gpiozero import OutputDevice
from time import sleep

relay1 = OutputDevice(26, active_high=False, initial_value=False)

print("Relä 1 PÅ")
relay1.on()

sleep(5)

print("Relä 1 AV")
relay1.off()

relay1.close()