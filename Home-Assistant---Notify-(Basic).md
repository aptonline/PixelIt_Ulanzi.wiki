Below is a simple Home Assistant integration that sends a message to PixelIt using the Notify integration and PixelIt API:

Add the following to your `configuration.yaml`

```
notify:
    name: pixelit
    platform: rest
    resource: http://your-PixelIt-ip/api/screen
    method: POST_JSON
    data:
      text:
        textString: "{{ message }}"
        scrollText: "auto"
        bigFont: true
        centerText: false
        scrollTextDelay: 40
        hexColor: "#FFFFFF"
        position:
          "x": 0
          "y": 0
```

then within your home assistant automation or script call it with the following:

```
service: notify.pixelit
data:
    message: "This is a test message from Home Assistant."
```