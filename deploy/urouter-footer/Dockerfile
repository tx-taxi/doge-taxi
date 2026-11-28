# Footer assets only. The root Dockerfile remains the normal full build.
FROM nvmlexfieesvcej03omudjgk:043db346950f565887974ce44fcf21813183c88e
USER root
COPY frontend/src/resources/urouter-footer.js /app/public/resources/urouter-footer.js
COPY frontend/src/resources/urouter/ /app/public/resources/urouter/
COPY deploy/urouter-footer/patch.cjs /tmp/patch-urouter-footer.cjs
RUN node /tmp/patch-urouter-footer.cjs /app/public doge d8c9b510f63b27b7 && rm /tmp/patch-urouter-footer.cjs
USER node
