Below is a simple Home Assistant integration that sends a message to your PixelIt using the Notify integration and PixelIt API:

Add the following to your Home Assistant `configuration.yaml` file making sure you change `your-pixelIt-ip` to your actual PixelIt ip:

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

then within your Home Assistant automation or script call it with the following:

```
service: notify.pixelit
data:
    message: "This is a test message from Home Assistant."
```

You should now see the message on your PixelIt display 😀.

NOTE: Feel free to customise settings like `bigFont`, `scrollTextdelay` and `HexColor` to your liking 👍