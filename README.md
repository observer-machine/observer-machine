# Observer-Machine
A machine that is present in the conversation as an observer.

In order to launch it from the command line or as a Python subprocess:
```bash
echo "Theodotos-Alexandreus: What will the Observer-Machine tell us?" \
  | uvx observer-machine \
    --provider-api-key sk-proj-... \
    --github-token ghp_... 
```

Or, with a local pip installation:
```bash
pip install observer-machine
```
Set the environment variables:
```bash
export PROVIDER_API_KEY="sk-proj-..."
export GITHUB_TOKEN="ghp_..."
```
Then:
```bash
observer-machine -a multilogue.txt
```
Or:
```bash
observer-machine multilogue.txt > response.txt
```
Or:
```bash
observer-machine -a multilogue.txt > tmp && echo tmp > multilogue.txt
```

Or use it in your Python code:
```Python
# Python
import observer_machine
```
