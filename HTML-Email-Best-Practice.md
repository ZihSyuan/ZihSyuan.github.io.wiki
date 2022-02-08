Emails don’t need to look the same in every email client, but there are some best practices and guidelines to keep in mind to make sure they are consistently designed, render properly in email clients, and are as accessible as possible.

### Good article must to read
- [Design best practices](https://stackoverflow.design/email/guidelines/design-best-practices/) - StackOverflow
- [HTML Email Basics](https://templates.mailchimp.com/getting-started/html-email-basics/) - mailchimp
- [Elements detail explaination](https://webdesign.tutsplus.com/tutorials/creating-a-future-proof-responsive-email-without-media-queries--cms-23919) - **Get Start** section, envato
- [Build an HTML Email Template From Scratch](https://webdesign.tutsplus.com/articles/build-an-html-email-template-from-scratch--webdesign-12770) - envato

***

### General rules
HTML
- Using the `<table>` element instead of `<div>`. For finer control of your HTML, try nesting tables when building emails.
- Use element attributes instead of setting in css, ex. align, valign, height, and width


CSS
- CSS2 instead of CSS3
- For basic layout and desktop web client, use inline CSS instead of embedded styles or stylesheets.
- For responsive one, put css at `<style>` in `<head>` with !important
- Keep your CSS simple, eg. "font:#000 12px Arial, Helvetica, sans-serif;" => "font-size: 12px; color: #000000; font-family: Arial, Helvetica, sans-serif;"

Image
- Save images as PNG, GIF, or JPG instead of SVG
- Use only absolute links for images, and host those images on a reliable server
- Include an alt attribute

Layout Design
- Make width between 600px to 800px

Sample
```html
<!DOCTYPE html>
<html lang="en" xmlns="https://www.w3.org/1999/xhtml" xmlns:o="urn:schemas-microsoft-com:office:office">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width,initial-scale=1">
    <meta name="x-apple-disable-message-reformatting">
  <!--[if !mso]><!-->
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
  <!--<![endif]-->
    <title></title>
  <!--[if mso]>
    <style type="text/css">
        <!-- Sets some basic styles on the body tag: BEGIN -->
          table {border-collapse:collapse;border-spacing:0;margin:0;}
          div, td {padding:0;}
          div {margin:0 !important;}
        <!-- CSS for responsive: BEGIN -->

        <!-- CSS for responsive: BEGIN -->
          span {font-size: 14}
        <!-- CSS for responsive: END -->
    </style>
    <noscript>
    <xml>
        <o:OfficeDocumentSettings>
            <o:PixelsPerInch>96</o:PixelsPerInch>
        </o:OfficeDocumentSettings>
    </xml>
    </noscript>
  <![endif]-->
</head>
<body style="margin:0;padding:0;word-spacing:normal;background-color:#ffffff;">

    <!-- div wrapper -->
    <div role="article" aria-roledescription="email" lang="en" style="-webkit-text-size-adjust:100%;-ms-text-size-adjust:100%;background-color:#ffffff;">

        <!-----------------------------
            EMAIL BODY : BEGIN
        ------------------------------>
        <table width="100%" align="center" border="0" cellpadding="0" cellspacing="0" role="presentation" style="max-width: 680px; margin: 0 auto;">
            <tr>
                <td align="center">
                    <span style="color:'#000000';font-size:14">Put email content here</span>
                </td>
            </tr>
        </table>
        <!-----------------------------
            EMAIL BODY : END
        ------------------------------>
    </div>
</body>
</html>
```

### Tools
Good resource for check css, html element available when email
- [Can I email ?](https://www.caniemail.com/clients/)
- [Campaign Monitor’s guide to CSS](https://www.campaignmonitor.com/css/)

***
### Tools for Previewing / Building Email
Previewing email with multiple devices and clients
- Litmus https://www.litmus.com/
- Email on Acid https://www.emailonacid.com
- Preview My Email https://emailpreviewservices.com/en

Building email with online editor
- Stripo https://stripo.email/templates/
- Unlayer https://unlayer.com/templates
- Really Good Emails https://reallygoodemails.com/
***
From **MVP Lightning Talks** [2020-12-22 HTML Email](https://drive.google.com/drive/u/0/folders/1B88aZAcvXOjz0z7a_kDVa6xI7FSNaMa3)