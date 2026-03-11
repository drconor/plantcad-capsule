# hash:sha256:c1806995409b972c46400a240c5f03a398cc2da02d0fb0d83b26a4d133099c74
ARG REGISTRY_HOST
FROM $REGISTRY_HOST/codeocean/pytorch:2.5.1-cuda12.4-cudnn9-devel

ARG DEBIAN_FRONTEND=noninteractive
ARG GIT_ASKPASS
COPY git-ask-pass /

ENV DEBIAN_FRONTEND=noninteractive
ENV HF_HOME=/workspace/.hf_home

RUN apt-get update && apt-get install -y \
    curl \
    wget \
    git \
    vim \
    build-essential \
    ca-certificates \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /workspace

RUN pip install --no-cache-dir \ 
    pandas==2.2.3 \
    scipy==1.15.2 \
    biopython==1.85 \
    scikit-learn==1.6.1 \
    matplotlib==3.10.1 \
    transformers==4.49.0 \
    peft==0.14.0 \
    datasets==3.3.2 \
    xgboost-cpu==2.1.4 \
    git+https://github.com/dridk/PyVCF3.git@1.0.4

RUN pip install --no-cache-dir --no-build-isolation \
    causal-conv1d==1.5.0.post8 \
    mamba-ssm==2.2.4



RUN conda install -y \
        jupyter==1.0.0 \
    && conda clean -ya

COPY postInstall /
RUN --mount=type=secret,id=secrets . /run/secrets/secrets \
    && /postInstall
