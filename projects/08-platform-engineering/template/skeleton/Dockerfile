FROM node:26.13.0-alpine

# This dependency-free service runs directly with Node.js. Package managers
# are unnecessary in the runtime image and increase its attack surface.
# Apply Alpine security fixes published after the base image was built
# (e.g. busybox, openssl), so the image doesn't wait on an upstream rebuild.
RUN apk upgrade --no-cache \
  && rm -rf /usr/local/lib/node_modules/npm \
  && rm -f /usr/local/bin/npm /usr/local/bin/npx

ENV NODE_ENV=production PORT=8080
WORKDIR /app
COPY --chown=node:node package.json ./
COPY --chown=node:node src ./src
USER node
EXPOSE 8080
CMD ["node", "src/server.js"]
