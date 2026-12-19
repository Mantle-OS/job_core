set(JOBCORE_DOCS
    ../README.md
    containers_overview.md
    gfx_overview.md
    lattice_overview.md
    simd_overview.md
    json_overview.md
    yaml_overview.md
    obj_overview.md
    core_overview.md
    text_overview.md
    binary_overview.md
)

add_custom_target(JobCore_Docs SOURCES ${JOBCORE_DOCS})
install(FILES ${JOBCORE_DOCS} DESTINATION ${CMAKE_INSTALL_DOCDIR})

set(JOBCORE_LICENSE
    ../LICENSE.txt
    ../COMMERCIAL.txt
)
add_custom_target(JobCore_LICENSE SOURCES ${JOBCORE_LICENSE})
install(FILES ${JOBCORE_LICENSE} DESTINATION "${CMAKE_INSTALL_DATADIR}/licenses/JobCore")
