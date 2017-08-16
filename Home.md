# Welcome to the E-Certificate 
> This code was written to print E-certificate for 2016 Shaastra students. 
> This offers printing certificate from data and also to email them the certificates
> Instructions are in the readme file
> this uses modules in npm like sendgrid(u could use nodemailer too for mailing),xls-to-json (to read and convert the excel file to json format), wkhtmltopdf for converting html to pdf file and few miscellaneous functions.

# Technique
> In this code we create a html file(easy job) with the certificate as background and names correctly positioned with the help of style properties.
> Then we create a pdf file from the html using wkhtmltopdf.
> Mailing is done if required
