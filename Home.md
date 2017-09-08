Welcome to the [son-analyze](https://github.com/sonata-nfv/son-analyze) wiki!. It contains documentation on the  [SONATA's](http://sonata-nfv.eu) `son-analyze` component, from how to use it to its architecture.

# Creating the `son-analyze` environment

With `son-analyze`, the end-user can write notebook integrated to the SONATA's SP and emulator.
To view and run these notebooks, a set of tools is necessary, the main one being [Jupyter](http://jupyter.org/).
To increase its ease of use, `son-analyze` encompasses and runs a Docker container for the end-user's development environment.

In a terminal, create the `son-analyze` environment with:
```
foo@bar:/tmp$ son-analyze bootstrap
>  Step 1/15 : FROM jupyter/base-notebook
>   ---> 95a3ddb47035
>  Step 2/15 : USER root
>   ---> Using cache
>   ---> ac38231ed943
>  Step 3/15 : RUN conda install -y icu
>   ---> Using cache
>   ---> c6f0a1b220a1
>  Step 4/15 : RUN conda install -y openblas
... omitted
>  Step 14/15 : RUN cp /son-analyze/son-scikit/src/son_scikit/resources/* /home/jovyan/work/
>   ---> Running in 18b1897124b5
>   ---> c1c83522fdc9
>  Removing intermediate container 18b1897124b5
>  Step 15/15 : WORKDIR /home/jovyan/work
>   ---> ad7ba0f910f4
>  Removing intermediate container 4308dc2994d9
>  Successfully built ad7ba0f910f4
>  Successfully tagged son-analyze-scikit:latest
```

This command will create a Docker image.
The first bootstrap can take some time depending on your internet connection and your host as the image creation process needs to download and compiles dependencies.


# Running the `son-analyze` environment

After its creation, the end-user can start and stop his environment at will.
Todo so, use the following command in a terminal:
```
foo@bar:/tmp$ son-analyze run
Browse http://localhost:8888 
Type Ctrl-C to exit

```

The `son-analyze` environment will keep running as long as this command is up.
You can then use the environment by browsing the displayed link.

Behind the scene, this command starts a container, as show in:
```
foo@bar:/tmp$ docker ps
CONTAINER ID        IMAGE                        COMMAND                  CREATED             STATUS              PORTS                    NAMES
fc97070a1f4f        son-analyze-scikit:latest    "tini -- start-not..."   57 seconds ago      Up 56 seconds       0.0.0.0:8888->8888/tcp   awesome_brahmagupta
```


# Accessing the `son-analyze` environment

When browsing the displayed link, you will land on the jupyter home page:

[ [[images/Home.png]] ](https://raw.githubusercontent.com/wiki/sonata-nfv/son-analyze/images/Home.png)
