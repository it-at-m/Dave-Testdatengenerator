# For documentation see https://jboss-container-images.github.io/openjdk/
FROM registry.access.redhat.com/ubi10/openjdk-21-runtime:1.24-23@sha256:b190d54fb11c6732a855c884dae8befbb06c6337d43ff79ff7318b540397d021

# Copy runnable jar to deployments
COPY target/*.jar /deployments/application.jar