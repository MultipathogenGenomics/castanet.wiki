We have compiled here some common issues and their solutions. If your issue isn't listed here, feel free to email us, or open up a [GitHub issue](https://github.com/MultipathogenGenomics/castanet/issues).

### I get an error message that says: "INFO:     127.0.0.1:55546 - "POST /end_to_end/ HTTP/1.1" 422 Unprocessable Entity"
This means that you are using the web-based GUI and you have submitted an invalid dialogue in the text window. Scroll down in your GUI window until you find the error details box, which should have given you a personalised error message. E.g. in the error below, the dialogue box tells us that we've input an invalid selection for the "Mapper" parameter, and should instead specify either "bwa" or "bowtie2". N.b. if you've deleted any of the syntax (commas, colons etc.), this can also cause a 422 error and might mean that you don't get a customised error message. In these cases, it's quickest to simply refresh the page and start fresh.
<img src="https://raw.githubusercontent.com/MultipathogenGenomics/castanet/docs/422_error_example.png" alt="drawing" width="500" />

### I closed the Castanet server mid-run, but now can't re-open it as I get this error message: "[Errno 98] Address already in use"
Users may either close the terminal and restart, or on Linux: ```$ lsof -i | grep uvicorn```, then ```$ sudo kill -9 XXXXX```, replacing XXXXX with the process ID identified from the first command.
