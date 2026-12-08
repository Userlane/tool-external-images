FROM docker.io/n8nio/n8n:3.5.4

USER root

RUN mkdir -p /home/node/.n8n/nodes \
    && cd /home/node/.n8n/nodes \
    && npm init -y \
    ### Add needed community nodes
    && npm install --omit=dev --legacy-peer-deps n8n-nodes-personio-hr \
    && chown -R node:node /home/node/.n8n

USER node
