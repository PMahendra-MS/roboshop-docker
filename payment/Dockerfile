FROM python:3.14
WORKDIR /pp
EXPOSE 8080
COPY *.py .
COPY requirements.txt
RUN pip intsall -r requirements
CMD ["gunicorn", "--config", "gunicorn.conf.py", "--no-control-socket", "payment:app"]
