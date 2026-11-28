# Footer assets only. The root Dockerfile remains the normal full build.
FROM nvmlexfieesvcej03omudjgk:ea0b9abc72e1db7d95224afc78787b2fdc5b2716
USER root
COPY frontend/src/resources/urouter-footer.js /app/public/resources/urouter-footer.js
COPY frontend/src/resources/urouter/ /app/public/resources/urouter/
COPY deploy/urouter-footer/patch.cjs /tmp/patch-urouter-footer.cjs
RUN node /tmp/patch-urouter-footer.cjs /app/public doge 22a4362d9760c10e && rm /tmp/patch-urouter-footer.cjs
USER node
