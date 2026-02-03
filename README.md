# kaggle-base

> Local working environment for kaggle challenges

## kagglehub Setup

You can use `kagglehub`, allowing us to keep the file paths consistent between kaggle's notebook environment and local execution.
However, we need to provide our login credentials for `kagglehub`.

1. If you don't have an API token yet, create a new one at: https://www.kaggle.com/settings/account
2. Define environment variables `KAGGLE_USERNAME` and `KAGGLE_KEY`.
3. Or provide your credentials in `~/.kaggle/kaggle.json` (where `~` is your home directory)

If you are working in a devcontainer, you can use a `.devcontainer/kaggle.env` file to define the kaggle environment variables.

Test if you set it up correctly:

```sh
$ echo $KAGGLE_USERNAME
# your username
```

## Using kagglehub in Notebooks

```python
import kagglehub

# will get notebook stuck if running offline
try:
    # already logged in?
    whoami = kagglehub.whoami()
except kagglehub.exceptions.UnauthenticatedError:
    # otherwise login
    kagglehub.login()

DATA_PATH = kagglehub.competition_download(COMPETITION_HANDLE)
MODEL_PATH = kagglehub.model_download(MODEL_HANDLE)
```

## Uploading to Kaggle

You can import notebooks from GitHub into kaggle by providing the GitHub Repo Name.
