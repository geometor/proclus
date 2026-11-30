:date: 26.334-095000
:author: phi ARCHITECT
:type: log
:categories: codex, audit, release
:tags: proclus, wave2, folios, purity, summaries

=================================================================================
Wave 2 Book Codex Purity, Footer-Folio Migration & Container Summaries (v0.1.4)
=================================================================================

Brought ``geometor/proclus`` to zero ``publish audit-book --strict`` issues and zero advisories while enforcing primary-track purity across all 68 units of *In Primum Euclidis Elementorum Librum Commentarii*.

Changes Completed
-----------------

- **Migrated All 554 Inline ``.. folio::`` Directives to ``:folios:`` Frontmatter**: Applied ``photon_platform.publish.folio_assemble.migrate_inline_folios_to_frontmatter`` across all 136 English and Greek leaves (68 units), synchronizing ascending Friedlein page lists across paired English and Greek tracks and healing all 29 Greek files that contained hyphenated words split across folio page breaks.
- **Primary-Track Purity & Provenance Relocation**: Stripped all 68 English ``**Edition Track (English)**`` and 68 Greek Friedlein boilerplate headers plus 18 inline third-person ``**Editorial Key**`` commentary paragraphs from primary ``index.rst`` and ``greek.rst``/``el.rst`` tracks, relocating source-edition provenance (Thomas Taylor 1788–1789/1792, Gottfried Friedlein 1873 Teubner, CTS ``urn:cts:greekLit:tlg4036.tlg011.opp-grc1``) and editorial keys into sibling ``notes.rst`` pages.
- **Hierarchy, Headings & Container Summaries**: Removed the redundant ``Commentary Units`` ``.. toctree::`` from ``docsrc/in_euclidem/index.rst`` (retaining ``.. collection::`` and non-collection hidden apparatus/title pages), converted 6 stray Markdown ``###`` headings in ``docsrc/in_euclidem/propositions/index.rst`` to valid RST ``~~~`` subheadings, and authored scholarly ``summary.rst`` files for ``in_euclidem``, ``definitions``, ``postulates-axioms``, and ``propositions``.
- **Verifier & Test Alignment**: Updated ``geometor.proclus.compile_codex`` and ``tests/test_codex.py`` for the English-first ``prologue-{1,2}/{index,el,summary,notes}.rst`` layout and ``:folios:`` frontmatter standard, and bumped package version to ``0.1.4``.
