# CCMI-Google ExploreCSR workshop - frequently asked questions

Table of Contents
=================
  * [What will I learn at the end of this workshop?](#takeaway)   
  * [Do I need to know any programming languages?](#prog)    
       * [I have never used Python before, what do I do?](#python)
       * [How do I run Python code?](#how-python)
  * [What is Colab?](#colab)
       * [How do I set it up?](#how-colab)
       * [Runtime - Hosted vs Local](#colab-runtime)
  * [What is cloud?](#cloud)
       * [What is an instance?](#gcp-instance)
       * [How do I do use colab with gcp?](#colab-gcp)
 <!-- * [Github basics - (both for this repo and potentially projects)](#github)   -->


FAQ
===

# <a name="takeaway"></a> What will I learn at the end of this workshop?           
- Workshop: 
    * Get a basic understanding of different aspects of computational intelligence with special application to media domain 
    * Interact with mentors in graduate school and industry 
    * Get a hands-on experience working on a computational media project  
- Project: 
    * Learn to set up a machine learning environment in google colab (see #colab) to do data analysis and interpretation. 
     work with different data modalities: learn to read data, pre-process it and feed it to different machine learning models to get predictions.
    *  further learn how to understand/interpret predictions of the different systems toward your project goal. 
- Softskills Workshop:
    * Interact with leaders in academia/industry to hone your soft skills  
    <!-- > [TODO]: Mention about grad school? -->         

# <a name="prog"></a> Do I need to know any programming languages?             
No, but we expect you to learn enough python programing to be able to understand/write basic modules discussed in the different workshops. We will be sharing most of the code you need, but understanding basic python programming is a skill we expect you will have by end of the workshop/project.  
### <a name="python"></a> I have never used Python before, what do I do?           
Not to worry! Python is a user friendly programming language that can be learnt easily. We recommend you get started with the following:
> https://realpython.com/python-first-steps/       
> https://docs.python-guide.org/intro/learning/
### <a name="how-python"></a> How do I run Python code?           
We recommend you run python inside Colab (see #colab). But if you would like to compile python locally on your laptop, we suggest you follow the following [guide](https://realpython.com/installing-python/). (compiling python locally can be a bit time consuming, so we really recommend you use colab which has pre-installed python)

# <a name="colab"></a> What is Colab?      
### <a name="how-colab"></a> How do I set it up?        
- Resources to get started with google colab:
    * [Basic intro to colab](https://colab.research.google.com/github/tensorflow/examples/blob/master/courses/udacity_intro_to_tensorflow_for_deep_learning/l01c01_introduction_to_colab_and_python.ipynb)
    * [Get started with python in colab](https://colab.research.google.com/notebooks/intro.ipynb)    
- Activity: Once you go through these resources, we recommend you
    - [ ] start a colab of your own
    - [ ] play around with the cells
    - [ ] add text/markdown
    - [ ] run the [colab](https://github.com/usc-sail/ccmi-explorecsr/tree/main/workshop-1) for workshop 1  

- **Workshop 1 assignment**: After you have become familiar with the workshop 1 material, we recommend you complete the simple assignment
    - Edit your profile image [here](https://docs.google.com/presentation/d/1n71Akv5ObX9oGE0XJr9pVgO8oLP8pqkmis5YTL-lA0w/) by performing one or more augmentation/filtering techniques presented in the video section
    - Record a sample of your voice, augment it using techniques shown in the audio section and add it to your slide

- Note: You will be using colab a lot (and also python language with some useful libraries like numpy, scipy, pandas etc) for workshops/project.     
      
### <a name="colab-runtime"></a> Runtime - Hosted vs Local
Runtime refers to the actual physical machine on which your piece of code written on colab will be executed. Colab by default offers a "hosted" CPU runtime for free for a limited time. Alternatively, there is an option to run code on your "local" machine as well. However, since you will be working with Machine Learning models for your projects, we recommend running code on more powerful machines (Google Cloud).

# <a name="cloud"></a> What is cloud?
Cloud refers to clusters of powerful machines which can be accessed and controlled over the internet. Cloud computing makes it easy to customize a machine (e.g, #CPUs, RAM, Storage) for short-term usage based on the required specifications for any task. For your projects, we will be using cloud-computing resources provide by Google, known as Google Cloud Platform ([Read More](https://www.zdnet.com/article/what-google-cloud-platform-is-and-why-youd-use-it/))
### <a name="gcp-instance"></a> What is an instance?
A Virtual Machine (VM) instance refers to a particular physical machine that is allocated upon request, given the required specifications. In this workshop series your mentor will be providing you access to a VM instance, so you do not have to worry about requesting instances. You can find details [here](https://cloud.google.com/compute/docs/instances) on how to connect to an instance and more.
### <a name="colab-gcp"></a>  How do I do use colab with gcp?
You can follow a few simple steps, outlined [here](https://github.com/usc-sail/ccmi-explorecsr/blob/main/gcp_colab_walkthrough.md), to integrate gcp runtime with a colab notebook. Your mentor should be able to provide you with the token link that you will need to connect gcp with colab.
<!--# <a name="github"></a> Github basics - (both for this repo and potentially projects)    -->

------------------
