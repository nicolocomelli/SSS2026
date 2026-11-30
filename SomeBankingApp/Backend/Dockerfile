FROM python

RUN apt-get update && apt-get install -y git 
RUN git clone -b develop https://github.com/mmenapace/SomeBankingApp /src

WORKDIR /src/backend

RUN pip install --no-cache-dir -r requirements.txt
RUN pip install --no-cache-dir fastapi

EXPOSE 8000

ENTRYPOINT [ "python", "-m", "uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]