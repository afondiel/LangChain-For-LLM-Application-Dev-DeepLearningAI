# LangChain for LLM Application Developement - DeepLearningAI


## Overview

Crash course on LangChain for LLM Application Developement by [DeepLearning.AI](https://learn.deeplearning.ai/langchain/lesson/1/introduction) and lectured by `Andrew Ng` and `Harrison Chase` [LangChain](https://python.langchain.com/docs/get_started/introduction.html) Founder.

## Course Plan

- [Lesson0: Introduction](#)
- [Lesson1: Models, Prompts and Parsers](#)
- [Lesson2: Memory](#)
- [Lesson3: Chains](#)
- [Lesson4: Question & Answer](#)
- [Lesson5: Evaluation](#)
- [Lesson6: Agents](#)
- [Conclusion](#)


## Setup & Dependencies

Setup & import your openai key: 

- [OpenAI Key](https://platform.openai.com/account/api-keys)

```python
import os
import openai

from dotenv import load_dotenv, find_dotenv
_ = load_dotenv(find_dotenv()) # read local .env file
openai.api_key = os.environ['OPENAI_API_KEY']
```

- OpenAI API call 

```python
def get_completion(prompt, model="gpt-3.5-turbo"):
    messages = [{"role": "user", "content": prompt}]
    response = openai.ChatCompletion.create(
        model=model,
        messages=messages,
        temperature=0, 
    )
    return response.choices[0].message["content"]
```
## Lab - Notebooks

|Chapter|Exercises|
|--|--|
|[Lesson1: Models, Prompts and Parsers](./lab/L1-Model_prompt_parser.ipynb)|[![Open notebook in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/afondiel/LangChain-For-LLM-Application-Dev-DeepLearningAI/blob/main/lab/L1-Model_prompt_parser.ipynb)|
|[Lesson2: Memory](./lab/L2-Memory.ipynb)|[![Open notebook in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/afondiel/LangChain-For-LLM-Application-Dev-DeepLearningAI/blob/main/lab/L2-Memory.ipynb)|
|[Lesson3: Chains](./lab/L3-Chains.ipynb)|[![Open notebook in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/afondiel/LangChain-For-LLM-Application-Dev-DeepLearningAI/blob/main/lab/L3-Chains.ipynb)|
|[Lesson4: Question & Answer](./lab/L4-QnA.ipynb)|[![Open notebook in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/afondiel/LangChain-For-LLM-Application-Dev-DeepLearningAI/blob/main/lab/L4-QnA.ipynb)|
|[Lesson5: Evaluation](./lab/L5-Evaluation.ipynb)|[![Open notebook in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/afondiel/LangChain-For-LLM-Application-Dev-DeepLearningAI/blob/main/lab/L5-Evaluation.ipynb)|
|[Lesson6: Agents](./lab/L6-Agents.ipynb)|[![Open notebook in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/afondiel/LangChain-For-LLM-Application-Dev-DeepLearningAI/blob/main/lab/L6-Agents.ipynb)|

## References

Main Course : 
- https://learn.deeplearning.ai/langchain/lesson/1/introduction

LangChain resources : 
- https://learn.deeplearning.ai/langchain/lesson/1/introduction

Others short Free Courses available on DeepLearning.AI : 
- https://learn.deeplearning.ai/





