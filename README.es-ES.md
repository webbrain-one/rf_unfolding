# Identificación de Sistemas RF No Lineales mediante Backpropagation

Este directorio contiene el código fuente utilizado para la cancelación de SI mediante redes neuronales basadas en modelos y redes neuronales de valor complejo.
El directorio contiene los siguientes subdirectorios:

* [applications](./applications): Contiene el código fuente para aplicaciones específicas, por ejemplo, cancelación full-duplex.
* [complex_nn](./complex_nn): Código fuente principal del proyecto, por ejemplo, definiciones personalizadas de capas, inicializadores, y demás.

El enfoque principal para las redes neuronales de valor complejo es el descrito [aquí](http://deeplearning.net/software/theano_versions/dev/proposals/complex_gradient.html) y [aquí](https://arxiv.org/abs/1005.5170).

## Configuración

Para configurar un entorno de conda, simplemente ejecute (en este directorio):

```
conda env create -f env_rf_unfolding.yml
```

Esto instalará todos los paquetes requeridos, incluyendo TensorFlow v2.

### Instalación Manual

Alternativamente, el siguiente conjunto de comandos proporcionará los paquetes necesarios utilizando Anaconda.
Esto asume que conda-forge ha sido añadido; de lo contrario, puede añadirse utilizando el comando:

```
conda config --append channels conda-forge
```

Para configurar el entorno, llame a (también puede comenzar clonando la base `conda create --name env_rf_unfolding --clone base`):

```
conda create -n env_rf_unfolding python=3.7
conda activate env_rf_unfolding
conda install -c anaconda pandas
conda install scipy
conda install -c conda-forge matplotlib
conda install seaborn scikit-learn
conda install -c conda-forge tqdm
conda install -c anaconda tensorflow
```
