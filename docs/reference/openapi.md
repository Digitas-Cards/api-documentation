---
hide:
  - toc
---

# OpenAPI explorer

!!! note
    This explorer is generated from annotations in the API source. Where it differs from the [guides](../guides/index.md), the guides describe current behaviour. Supplier payment and mobile-user endpoints are documented in the guides only.

<div id="redoc-container"></div>
<script src="https://cdn.redoc.ly/redoc/v2.1.5/bundles/redoc.standalone.js"></script>
<script>
  Redoc.init("../../assets/openapi.json", {
    hideDownloadButton: false,
    expandResponses: "200,201",
    scrollYOffset: 64
  }, document.getElementById("redoc-container"));
</script>
