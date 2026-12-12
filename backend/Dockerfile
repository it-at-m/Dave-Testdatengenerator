# For documentation see https://jboss-container-images.github.io/openjdk/
FROM registry.access.redhat.com/ubi10/openjdk-21-runtime:1.24-25@sha256:13a598dbd025ca0e8af361495ed1bd2210b1e05a29c3bf1c086d3ef3c5c4c0aa

# Copy runnable jar to deployments
COPY target/*.jar /deployments/application.jar