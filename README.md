# Advising-Machine
A Machine that gives advice.

In order to launch it from the command line or as a Python subprocess:
```bash
echo "Theodotos-Alexandreus: I need your advice, machine." \
  | uvx advising-machine \
    --provider-api-key=sk-proj-... \
    --github-token=ghp_... 
```

Or, with a local pip installation:
```bash
pip install advising-machine
```
Set the environment variables:
```bash
export PROVIDER_API_KEY="sk-proj-..."
export GITHUB_TOKEN="ghp_..."
```
Then:
```bash
advising-machine multilogue.txt
```
Or:
```bash
advising-machine multilogue.txt new_turn.txt
```
Or:
```bash
cat multilogue.txt | advising-machine
```
Or:
```bash
cat multilogue.txt | advising-machine > multilogue.txt
```
Or: 
```bash
(cat multilogue.txt; echo:"Theodotos: What do you think, Advising-Machine?") \
  | advising-machine
```
Or:
```bash
cat multilogue.txt new_turn.txt | advising-machine
```
Or:
```bash
cat multilogue.txt new_turn.txt | advising-machine > multilogue.txt
```
Or, if you have installed other machines:
```bash
cat multilogue.md | advising-machine \
  | summarizing-machine | judging-machine > summary_judgment.md
```

Or use it in your Python code:
```Python
# Python
import advising_machine
```
