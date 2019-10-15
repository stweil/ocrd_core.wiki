## OCR-D Installation on NVIDIA Jetson Nano and Xavier

Several OCR related tools use TensorFlow for Python 3. Installation can be tricky for ARM systems. These commands install TensorFlow with NVIDIA GPU support.

Install required packages for your Linux distribution.

    # Install Debian / Ubuntu packages.
    sudo apt install libhdf5-dev

It is suggested to install all Python code in a virtual environment, so create and activate one.

    # Create a virtual environment for Python 3.
    python3 -m venv $HOME/venv

Now install the Python modules for TensorFlow.

    # Install requirements needed by tensorflow-gpu.
    pip install astor google-pasta grpcio termcolor keras-applications keras-preprocessing wrapt
    # Some Python modules are required with version restrictions.
    pip install gast==0.2.2 "tensorboard<1.15.0" "tensorflow-estimator<1.15.0rc0"
    # Install NVIDIA TensorFlow with GPU support for Nano and Xavier.
    pip install --pre --extra-index-url https://developer.download.nvidia.com/compute/redist/jp/v42 tensorflow-gpu
