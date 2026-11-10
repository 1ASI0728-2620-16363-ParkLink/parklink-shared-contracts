# Contratos compartidos

Define los esquemas y mensajes compartidos que utilizan los componentes del backend.

## Responsabilidades

- Incluye esquemas de validación, estructuras de mensajes e identificadores de intercambio.
- Es una biblioteca de compilación: no es un servicio de red ni una base de datos compartida.

## Tecnologías

TypeScript y Zod.

## Arquitectura C4

El diagrama muestra una **vista de contenedores C4** centrada en este componente y sus relaciones relevantes. Se genera desde [Structurizr DSL](docs/architecture/workspace.dsl) con los estilos predeterminados, sin colores personalizados. Las flechas indican la dirección de cada interacción. El diagrama se conserva en inglés.

![Diagrama C4 de Contratos compartidos](docs/architecture/containers.svg)

La vista muestra ejemplos de componentes que consumen la biblioteca. Como se integra durante la compilación, no se representa como un contenedor desplegable independiente.

Para consultar o regenerar el diagrama, abra `docs/architecture/workspace.dsl` en Structurizr. Con Structurizr CLI y Graphviz instalados:

```sh
structurizr.sh validate -workspace docs/architecture/workspace.dsl
mkdir -p /tmp/parklink-diagram
structurizr.sh export -workspace docs/architecture/workspace.dsl -format dot -output /tmp/parklink-diagram
dot -Tsvg /tmp/parklink-diagram/structurizr-Containers.dot -o docs/architecture/containers.svg
```

## Compilación en el espacio integrado

```sh
npm ci
npm run build:shared
npm run build -w @parklink/contracts
```

## Relación con el proyecto

Este repositorio es una copia independiente de `packages/shared-contracts` en [parklink-platform](https://github.com/1ASI0728-2620-16363-ParkLink/parklink-platform). Use el espacio integrado para la configuración npm, las dependencias compartidas, el contexto de Docker, las pruebas y la infraestructura local. Los repositorios no se sincronizan automáticamente.
