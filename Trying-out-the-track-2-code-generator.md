## Track 2 Code Generator
We're working on a new code generator that's compliant with the [Azure SDK Design Guidelines for Go](https://azure.github.io/azure-sdk/golang_introduction.html).  This is a new codebase, written in TypeScript.

While some concepts and constructs are similar to track 1 generated code, it is not a drop-in replacement.

## Install Autorest v3
* npm install -g autorest

The track 2 generator requires autorest.core v3 >= 3.0.6258.  If you already have autorest installed, please perform an `autorest --reset` which should update you to the latest version.

## Using the Track 2 Generator

Below shows an example command for generating a track 2 data-plane client:
```
autorest --use=@autorest/go-4.0.0-preview.21 <path to readme> --tag=<tag> --file-prefix="zz_generated_" --modelerfour.lenient-model-deduplication --license-header=MICROSOFT_MIT_NO_VERSION --output-folder=<output folder path> --security=AADToken --security-scopes="<data-plane credential scopes>" --module=<module name> --openapi-type="data-plane"
```

Preview and GA builds are also published on https://www.npmjs.com/package/@autorest/go.

```
--use=@autorest/go@4.0.0-preview.21
```