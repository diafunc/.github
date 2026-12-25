# Diafunc

Diafunc is a data science platform. You upload a table and choose what to predict. An automated analysis finds a
readable model, a formula you can read and check, tests it on rows it set aside, and writes the full report around it.
The platform runs at [diafunc.com](https://diafunc.com).

This organization holds the open-source parts of Diafunc: the public API specification, the format of the portable
model document, and the client libraries and command line that work with the platform. They are published under the
Apache License 2.0, each repository when it is released.

## Working with Diafunc from code

- [REST API](https://diafunc.com/documentation/apis): every operation of the platform over HTTP, described by one
  OpenAPI specification at `https://diafunc.com/api/v1/openapi.yaml`.
- [Command line](https://diafunc.com/documentation/cli): `npm install -g @diafunc/cli`.
- [MCP server](https://diafunc.com/documentation/apis/mcp): an assistant that speaks the Model Context Protocol can
  create, run and read analyses.
- [Developers](https://diafunc.com/developers): an overview of all of these, with a first run from start to finish.

## Contact

- Questions about the platform: [diafunc.com/contact](https://diafunc.com/contact)
- Security reports: security@diafunc.com (see [SECURITY.md](https://github.com/diafunc/.github/blob/main/SECURITY.md))
