from kivy.app import App
from kivy.uix.boxlayout import BoxLayout
from kivy.uix.button import Button
from kivy.uix.label import Label
from kivy.core.window import Window
import requests, socket

Window.clearcolor = (0, 0, 0, 1)

class GhostShield(BoxLayout):
    def __init__(self, **kwargs):
        super().__init__(orientation='vertical', padding=20, spacing=15, **kwargs)
        self.add_widget(Label(text='GHOST SHIELD X', font_size='32sp', bold=True, color=(0,1,0.4,1)))
        self.result = Label(text='System Ready...\nScan layi button dabao', font_size='16sp', color=(1,1,1,1), halign='center')
        self.add_widget(self.result)
        btn = Button(text='> FULL SCAN KARO', background_color=(0,0.6,0.3,1), font_size='18sp')
        btn.bind(on_press=self.scan)
        self.add_widget(btn)

    def scan(self, instance):
        self.result.text = "[ Scanning... ]"
        try:
            data = requests.get("https://ipapi.co/json/", timeout=8).json()
            s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
            s.connect(("8.8.8.8", 80))
            local_ip = s.getsockname()[0]
            s.close()
            org = data.get('org','-')
            score = "85/100 SAFE" if "VPN" in org.upper() else "40/100 DANGER - VPN ON KARO"
            self.result.text = f"IP: {data.get('ip')}\nCity: {data.get('city')}, {data.get('country_name')}\nCompany: {org}\nLocal IP: {local_ip}\n\nSAFETY: {score}"
        except:
            self.result.text = "Error: Internet ON karo"

class GhostApp(App):
    def build(self):
        return GhostShield()

if __name__ == '__main__':
    GhostApp().run()
