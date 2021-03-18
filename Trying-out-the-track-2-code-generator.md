## Track 2 Code Generator
We're working on a new code generator that's compliant with the [Azure SDK Design Guidelines for Go](https://azure.github.io/azure-sdk/golang_introduction.html).  This is a new codebase, written in TypeScript.

While some concepts and constructs are similar to track 1 generated code, it is not a drop-in replacement.

## Install Autorest v3
* npm install -g autorest

The track 2 generator requires autorest.core v3 >= 3.0.6258.  If you already have autorest installed, please perform an `autorest --reset` which should update you to the latest version.

## Using the Track 2 Generator
Dev builds of the track 2 generator (v4.0.0-*) can be found [here](https://github.com/Azure/autorest.go/releases).  When invoking autorest, include a `--use` switch with a value of the complete path to the build you want to use.  Here's an example.

```
--use=https://github.com/Azure/autorest.go/releases/download/v4.0.0-20200506.2/autorest-go-4.0.0-20200506.2.tgz
```

Below shows the full command for generating a track 2 client
```
autorest --use=. <path to readme> --tag=<tag> --file-prefix="zz_generated_" --modelerfour.lenient-model-deduplication --license-header=MICROSOFT_MIT_NO_VERSION --output-folder=<output folder path> --credential-scope="<data-plane credential scope>" --module="<module name, should start with az<module name here>>" --openapi-type="data-plane"
```

Preview and GA builds are also published on https://www.npmjs.com/package/@autorest/go.

```
--use=@autorest/go@4.0.0-preview.5
```