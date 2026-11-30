# OpenApi Specifications

## auth-service
docker command:
```bash
cd authService
docker run --rm \
  -v ${PWD}:/local \
  openapitools/openapi-generator-cli:latest generate \
  -i /local/auth-service.yaml \
  -g spring \
  -o /local/target \
  --additional-properties=apiPackage=org.sageDelta.auth_service.api,modelPackage=org.sageDelta.auth_service.model,useSpringBoot3=true,interfaceOnly=true,useJakartaEe=true,javaVersion=21 \
   --skip-validate-spec
```

## password-mananger
docker command 

```bash
docker run --rm \
  -v ${PWD}:/local \
  openapitools/openapi-generator-cli:latest generate \
  -i /local/password-manager.yaml \
  -g spring \
  -o /local/target \
  --additional-properties=apiPackage=com.kekkaishield.passwordManager.api,modelPackage=com.kekkaishield.passwordManager.model,useSpringBoot3=true,interfaceOnly=true,useJakartaEe=true,javaVersion=21 \
   --skip-validate-spec
```
