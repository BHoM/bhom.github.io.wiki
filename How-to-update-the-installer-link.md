This page shows how to update the link the a new installer for the bhom.xyz website.

Each link, in every part of the website, points to a single page https://bhom.xyz/installer, which contains the link to the actual installer.

There are two main assets to take care of:
- Upload the new installer file
- Update the installer link in the website source code


### Upload the new installer file
The installer files are locate in the `bhom.github.io\assets\installers` folder:
```
bhom.github.io
  |-_data
  |-_includes
  |-_layouts
  |-_sass
  |-assets
  |-assets
    |-css
    |-fonts
    |-images
    |-installers
        |-installer.exe
    |-samples
    |-video
  |-docs
  |-pages
```
Upload the new installer file in that folder.


### Updating the installer link
The source code of the page can be found at: https://github.com/BHoM/bhom.github.io/blob/master/pages/installer.html
```
bhom.github.io
  |-_data
  |-_includes
  |-_layouts
  |-_sass
  |-assets
  |-docs
  |-pages
    |-installer
```

The source code will look similar to this:
```html
---
permalink: /installer/
---
<head>
	<script>
		(function redirect() {
			window.location = window.location = "https://bhom.xyz/assets/installers/BHoM_v2.2.beta.0.exe";
			setTimeout(function(){
				window.location = "https://github.com/BHoM/documentation/wiki";
			}, 500);
		})();
	</script>
</head>
<body>

</body>
```

To update the link to the installer, replace the value of `window.location` with 
`window.location = "https://bhom.xyz/assets/installers/{NAME_OF_THE_UPLOADED_INSTALLER_FILE}.exe";`