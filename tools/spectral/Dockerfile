ARG GOLANG
FROM ${GOLANG}

ARG SPECTRAL_VERSION

RUN apt update && \
    apt install -y libc6 libatomic1 libgcc1 libstdc++6 && \
    apt install -y wget 

# 安装 node 
RUN wget https://ftp.loongnix.cn/nodejs/LoongArch/dist/v18.20.2/node-v18.20.2-linux-loong64.tar.gz \
    && tar xf node-v18.20.2-linux-loong64.tar.gz -C /usr/local --strip-components=1 \
    && node --version \
    && npm --version

# 安装spectral
RUN npm config set registry https://registry.loongnix.cn:4873 \
    && npm install -g yarn \
    && yarn global add @stoplight/spectral-cli@6.1.0 \
    && spectral --version

ENTRYPOINT ["/usr/local/bin/spectral"]
CMD ["--version"]
