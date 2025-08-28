import time
from plyer import notification
import pyttsx3
import psutil
from playsound import playsound

def notify_user():

    notification.notify(
        title="Battery Full Alert",
        message="Your phone battery is fully charged!",
        #app_icon="path/to/your/icon.ico"  # Optional app icon
    )

    engine = pyttsx3.init()
    engine.say("Your phone battery is fully charged!")
    engine.runAndWait()

    # Play the alarm sound
    alarm_path = r"C:\Users\user\Downloads\australia-eas-alarm-267664.mp3"
    playsound(alarm_path)

def check_battery_status():
    """
    Monitors battery status and triggers notification/alert when fully charged.
    """
    while True:
        try:
            battery = psutil.sensors_battery()
            if battery.percent == 95:
                notify_user()
                break
        except Exception as e:
            print(f"Error checking battery status: {e}")
        time.sleep(60)  # Check every 60 seconds

if __name__ == "__main__":
    check_battery_status()
