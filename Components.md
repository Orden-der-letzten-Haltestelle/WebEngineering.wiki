# Navbar
To be implement Navbar on your page, you need to set a placeholder like that:
```html
<div id="header-placeholder"></div>
```
and a script:
```html
    <script>
        fetch("/components/navbar/navbar.html")
            .then((response) => response.text())
            .then((data) => {
                document.getElementById("header-placeholder").innerHTML = data
            })
    </script>
```

This will then place the header inside of the #header-placeholder div.

