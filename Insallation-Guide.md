Want to Install BlocklyML in your machine? 
Its very simple.

## pre-requisits

```bash
    python3
    docker
    pip
```

**It is recommended to use conda/pip virtual environment before installing**

*pip env steps: https://packaging.python.org/en/latest/guides/installing-using-pip-and-virtual-environments/*

*conda env steps: https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html*


1. **Clone this repo**

```bash
git clone https://github.com/chekoduadarsh/BlocklyML
```

After cloning the repo you can either follow the Docker Method or Flask Method

2. **Install**
follow one of the follwing method

    *  **Docker Method**

    BlocklyML can run on Docker with the following command :cd:

    ```bash
    docker run blocklyml-docker
    ```

    *  **Flask Method**

    Install the requirements from requirements.txt with the following command

    ```bash
    pip install -r requirements.txt 
    ```

    then you can run the application by

    ```bash
    python app.py
    ```

Simple as that 💯 