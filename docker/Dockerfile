# FROM nvidia/cuda:12.8.0-cudnn-runtime-ubuntu22.04
# FROM nvidia/cuda:12.4.1-cudnn-devel-ubuntu22.04
FROM nvidia/cuda:12.8.0-cudnn-devel-ubuntu22.04

# Set the timezone
ENV TZ=US/Pacific
RUN ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone

# Update and install essential libraries and tools
RUN apt-get update --fix-missing && \
    apt-get install -y libgtk2.0-dev && \
    apt-get install -y wget bzip2 ca-certificates curl git vim tmux g++ gcc build-essential cmake checkinstall gfortran libjpeg8-dev libtiff5-dev pkg-config yasm libavcodec-dev libavformat-dev libswscale-dev libdc1394-dev libxine2-dev libv4l-dev qtbase5-dev qtchooser qt5-qmake qtbase5-dev-tools libgtk2.0-dev libtbb-dev libatlas-base-dev libfaac-dev libmp3lame-dev libtheora-dev libvorbis-dev libxvidcore-dev libopencore-amrnb-dev libopencore-amrwb-dev x264 v4l-utils libprotobuf-dev protobuf-compiler libgoogle-glog-dev libgflags-dev libgphoto2-dev libhdf5-dev doxygen libflann-dev libboost-all-dev proj-data libproj-dev libyaml-cpp-dev cmake-curses-gui libzmq3-dev freeglut3-dev

# Install pybind11
RUN cd / && git clone https://github.com/pybind/pybind11 && \
    cd pybind11 && git checkout v2.10.0 && \
    mkdir build && cd build && cmake .. -DCMAKE_BUILD_TYPE=Release -DPYBIND11_INSTALL=ON -DPYBIND11_TEST=OFF && \
    make -j6 && make install

# Install Eigen
RUN cd / && wget https://gitlab.com/libeigen/eigen/-/archive/3.4.0/eigen-3.4.0.tar.gz && \
    tar xvzf ./eigen-3.4.0.tar.gz && \
    cd eigen-3.4.0 && \
    mkdir build && \
    cd build && \
    cmake .. && \
    make install

# Switch to bash shell
SHELL ["/bin/bash", "--login", "-c"]

# Install Miniconda
RUN cd / && wget --quiet https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh -O /miniconda.sh && \
    /bin/bash /miniconda.sh -b -p /opt/conda && \
    /opt/conda/bin/conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/main && \
    /opt/conda/bin/conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/r && \
    ln -s /opt/conda/etc/profile.d/conda.sh /etc/profile.d/conda.sh && \
    echo ". /opt/conda/etc/profile.d/conda.sh" >> ~/.bashrc && \
    /bin/bash -c "source ~/.bashrc" && \
    /opt/conda/bin/conda update -n base -c defaults conda -y && \
    /opt/conda/bin/conda create -n foundationpose_ros python=3.10

# Add conda to PATH
ENV PATH $PATH:/opt/conda/envs/my/bin

# Activate conda environment and install Python packages
RUN conda init bash && \
    echo "conda activate foundationpose_ros" >> ~/.bashrc && \
    conda activate foundationpose_ros && \
    # 2. UPDATED PYTORCH COMMAND
    # This installs the latest stable PyTorch, torchvision, and torchaudio
    pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121 && \
    pip install "git+https://github.com/facebookresearch/pytorch3d.git@stable" && \
    pip install scipy joblib scikit-learn ruamel.yaml trimesh pyyaml opencv-python imageio open3d transformations warp-lang einops kornia pyrender pyrealsense2

# Clone and install nvdiffrast
RUN cd / && git clone https://github.com/NVlabs/nvdiffrast && \
    conda activate foundationpose_ros && cd /nvdiffrast && pip install .

# Set environment variable for OpenEXR support in OpenCV
ENV OPENCV_IO_ENABLE_OPENEXR=1

# Install additional Python packages
RUN conda activate foundationpose_ros && \
    pip install scikit-image meshcat webdataset pyrealsense2 omegaconf pypng roma seaborn opencv-contrib-python openpyxl wandb imgaug Ninja xlsxwriter timm albumentations xatlas rtree nodejs jupyterlab objaverse g4f ultralytics==8.0.120 pycocotools videoio numba && \
    conda install -y -c anaconda h5py

# Set DEBIAN_FRONTEND to noninteractive to avoid prompts during apt installs
ENV DEBIAN_FRONTEND=noninteractive

# --- 1. Locale Setup ---
# Install locales, generate en_US.UTF-8, and set it as the default
RUN apt-get update && \
    apt-get install -y locales && \
    locale-gen en_US.UTF-8 && \
    update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
    
# Set the LANG environment variable for all subsequent commands and the final image
ENV LANG=en_US.UTF-8

# --- 2. Add ROS 2 Repository ---
# Install prerequisites, add 'universe' repo, get the ROS GPG key & sources
RUN apt-get update && \
    apt-get install -y \
        software-properties-common \
        curl \
    && add-apt-repository universe && \
    apt-get update && \
    # Get latest version tag for ros-apt-source
    export ROS_APT_SOURCE_VERSION=$(curl -s https://api.github.com/repos/ros-infrastructure/ros-apt-source/releases/latest | grep -F "tag_name" | awk -F\" '{print $4}') && \
    # Download the .deb package
    curl -L -o /tmp/ros2-apt-source.deb "https://github.com/ros-infrastructure/ros-apt-source/releases/download/${ROS_APT_SOURCE_VERSION}/ros2-apt-source_${ROS_APT_SOURCE_VERSION}.$(. /etc/os-release && echo ${UBUNTU_CODENAME:-${VERSION_CODENAME}})_all.deb" && \
    # Install the package
    dpkg -i /tmp/ros2-apt-source.deb && \
    # Clean up the downloaded file
    rm /tmp/ros2-apt-source.deb

# --- 3. Install ROS 2 and Dependencies ---
# This is your final block of commands, combined into one layer
# It starts with 'apt update' (crucial after adding new repo) and 'apt upgrade'
RUN apt-get update && \
    apt-get upgrade -y && \
    apt-get install -y --no-install-recommends \
        ros-humble-desktop \
        ros-humble-librealsense2* \
        ros-humble-realsense2-* \
        python3-pip \
        python3-opencv \
        python3-tk \
        ros-humble-cv-bridge \
        ros-humble-sensor-msgs \
        ros-humble-geometry-msgs \
    # Clean up apt cache to reduce image size
    && rm -rf /var/lib/apt/lists/*

# RUN source ~/miniconda3/bin/activate

# Set shell to bash
ENV SHELL=/bin/bash
RUN ln -sf /bin/bash /bin/sh

# Set working directory
WORKDIR /app

# Install Python dependencies using pip
RUN pip3 install --no-cache-dir \
    numpy \
    scipy \
    trimesh \
    ultralytics \
    pyquaternion \
    pillow \
    rospkg
    # rclpy
    
# This is the fix we discussed for Conda + ROS compatibility
RUN conda install -c conda-forge libstdcxx-ng

# Copy project files into the container
COPY . /app

RUN source /opt/ros/humble/setup.bash

# # Set entry point
# ENTRYPOINT ["/bin/bash", "-c", "source /opt/ros/humble/setup.bash"]
# ENV ROS_DISTRO=humble

# # ... (all your other Dockerfile steps: FROM, RUN, etc.)

# This CMD will be executed when you run the container
# CMD ["/bin/bash", "-c", "source /opt/ros/${ROS_DISTRO}/setup.bash && \
#                           conda run -n foundationpose_ros \
#                           python ./FoundationPoseROS2/foundationpose_ros_multi.py"]







# FROM nvidia/cuda:12.8.0-cudnn-runtime-ubuntu22.04

# # Set the timezone
# ENV TZ=US/Pacific
# RUN ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone

# # Update and install essential libraries and tools
# RUN apt-get update --fix-missing && \
#     apt-get install -y libgtk2.0-dev && \
#     apt-get install -y wget bzip2 ca-certificates curl git vim tmux g++ gcc build-essential cmake checkinstall gfortran libjpeg8-dev libtiff5-dev pkg-config yasm libavcodec-dev libavformat-dev libswscale-dev libdc1394-dev libxine2-dev libv4l-dev qtbase5-dev qtchooser qt5-qmake qtbase5-dev-tools libgtk2.0-dev libtbb-dev libatlas-base-dev libfaac-dev libmp3lame-dev libtheora-dev libvorbis-dev libxvidcore-dev libopencore-amrnb-dev libopencore-amrwb-dev x264 v4l-utils libprotobuf-dev protobuf-compiler libgoogle-glog-dev libgflags-dev libgphoto2-dev libhdf5-dev doxygen libflann-dev libboost-all-dev proj-data libproj-dev libyaml-cpp-dev cmake-curses-gui libzmq3-dev freeglut3-dev

# # Install pybind11
# RUN cd / && git clone https://github.com/pybind/pybind11 && \
#     cd pybind11 && git checkout v2.10.0 && \
#     mkdir build && cd build && cmake .. -DCMAKE_BUILD_TYPE=Release -DPYBIND11_INSTALL=ON -DPYBIND11_TEST=OFF && \
#     make -j6 && make install

# # Install Eigen
# RUN cd / && wget https://gitlab.com/libeigen/eigen/-/archive/3.4.0/eigen-3.4.0.tar.gz && \
#     tar xvzf ./eigen-3.4.0.tar.gz && \
#     cd eigen-3.4.0 && \
#     mkdir build && \
#     cd build && \
#     cmake .. && \
#     make install

# # Switch to bash shell
# SHELL ["/bin/bash", "--login", "-c"]

# # Install Miniconda
# RUN cd / && wget --quiet https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh -O /miniconda.sh && \
#     /bin/bash /miniconda.sh -b -p /opt/conda && \
#     /opt/conda/bin/conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/main && \
#     /opt/conda/bin/conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/r && \
#     ln -s /opt/conda/etc/profile.d/conda.sh /etc/profile.d/conda.sh && \
#     echo ". /opt/conda/etc/profile.d/conda.sh" >> ~/.bashrc && \
#     /bin/bash -c "source ~/.bashrc" && \
#     /opt/conda/bin/conda update -n base -c defaults conda -y && \
#     /opt/conda/bin/conda create -n foundationpose_ros python=3.10

# # Add conda to PATH
# ENV PATH $PATH:/opt/conda/envs/my/bin

# # Activate conda environment and install Python packages
# RUN conda init bash && \
#     echo "conda activate foundationpose_ros" >> ~/.bashrc && \
#     conda activate foundationpose_ros && \
#     pip install torchvision==0.16.0+cu121 torchaudio==2.1.0 torch==2.1.0+cu121 --index-url https://download.pytorch.org/whl/cu121 && \
#     pip install "git+https://github.com/facebookresearch/pytorch3d.git@stable" && \
#     pip install scipy joblib scikit-learn ruamel.yaml trimesh pyyaml opencv-python imageio open3d transformations warp-lang einops kornia pyrender pyrealsense2

# # Clone and install nvdiffrast
# RUN cd / && git clone https://github.com/NVlabs/nvdiffrast && \
#     conda activate foundationpose_ros && cd /nvdiffrast && pip install .

# # Set environment variable for OpenEXR support in OpenCV
# ENV OPENCV_IO_ENABLE_OPENEXR=1

# # Install additional Python packages
# RUN conda activate foundationpose_ros && \
#     pip install scikit-image meshcat webdataset pyrealsense2 omegaconf pypng roma seaborn opencv-contrib-python openpyxl wandb imgaug Ninja xlsxwriter timm albumentations xatlas rtree nodejs jupyterlab objaverse g4f ultralytics==8.0.120 pycocotools videoio numba && \
#     conda install -y -c anaconda h5py

# # Set DEBIAN_FRONTEND to noninteractive to avoid prompts during apt installs
# ENV DEBIAN_FRONTEND=noninteractive

# # --- 1. Locale Setup ---
# # Install locales, generate en_US.UTF-8, and set it as the default
# RUN apt-get update && \
#     apt-get install -y locales && \
#     locale-gen en_US.UTF-8 && \
#     update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
    
# # Set the LANG environment variable for all subsequent commands and the final image
# ENV LANG=en_US.UTF-8

# # --- 2. Add ROS 2 Repository ---
# # Install prerequisites, add 'universe' repo, get the ROS GPG key & sources
# RUN apt-get update && \
#     apt-get install -y \
#         software-properties-common \
#         curl \
#     && add-apt-repository universe && \
#     apt-get update && \
#     # Get latest version tag for ros-apt-source
#     export ROS_APT_SOURCE_VERSION=$(curl -s https://api.github.com/repos/ros-infrastructure/ros-apt-source/releases/latest | grep -F "tag_name" | awk -F\" '{print $4}') && \
#     # Download the .deb package
#     curl -L -o /tmp/ros2-apt-source.deb "https://github.com/ros-infrastructure/ros-apt-source/releases/download/${ROS_APT_SOURCE_VERSION}/ros2-apt-source_${ROS_APT_SOURCE_VERSION}.$(. /etc/os-release && echo ${UBUNTU_CODENAME:-${VERSION_CODENAME}})_all.deb" && \
#     # Install the package
#     dpkg -i /tmp/ros2-apt-source.deb && \
#     # Clean up the downloaded file
#     rm /tmp/ros2-apt-source.deb

# # --- 3. Install ROS 2 and Dependencies ---
# # This is your final block of commands, combined into one layer
# # It starts with 'apt update' (crucial after adding new repo) and 'apt upgrade'
# RUN apt-get update && \
#     apt-get upgrade -y && \
#     apt-get install -y --no-install-recommends \
#         ros-humble-desktop \
#         ros-humble-librealsense2* \
#         ros-humble-realsense2-* \
#         python3-pip \
#         python3-opencv \
#         python3-tk \
#         ros-humble-cv-bridge \
#         ros-humble-sensor-msgs \
#         ros-humble-geometry-msgs \
#     # Clean up apt cache to reduce image size
#     && rm -rf /var/lib/apt/lists/*

# # RUN source ~/miniconda3/bin/activate

# # Set shell to bash
# ENV SHELL=/bin/bash
# RUN ln -sf /bin/bash /bin/sh

# # Set working directory
# WORKDIR /app

# # Install Python dependencies using pip
# RUN pip3 install --no-cache-dir \
#     numpy \
#     scipy \
#     trimesh \
#     ultralytics \
#     pyquaternion \
#     pillow \
#     rospkg
#     # rclpy

# RUN conda install -c conda-forge libstdcxx-ng

# # Copy project files into the container
# COPY . /app

# # # Set entry point
# # # ENTRYPOINT ["/bin/bash", "-c", "source /opt/ros/humble/setup.bash && python3 main.py"]
# # ENV ROS_DISTRO=humble

# # # ... (all your other Dockerfile steps: FROM, RUN, etc.)

# # # This CMD will be executed when you run the container
# # CMD ["/bin/bash", "-c", "source /opt/ros/${ROS_DISTRO}/setup.bash && \
# #                           conda run -n foundationpose_ros \
# #                           python ./FoundationPoseROS2/foundationpose_ros_multi.py"]
