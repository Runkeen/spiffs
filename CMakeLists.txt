ucore_declare_component(
    NAME spiffs
    FILES src/spiffs_cache.c
         src/spiffs_check.c
         src/spiffs_gc.c
         src/spiffs_hydrogen.c
         src/spiffs_nucleus.c
    PUBLIC_DEPENDS uhal
    PUBLIC_INCLUDE_DIRECTORIES src/ src/default/
)

