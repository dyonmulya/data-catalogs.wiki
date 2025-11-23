<h1>🗣️ Speechs</h1>

```mermaid
erDiagram
    LANGUAGE_FAMILIES ||--|{ LANGUAGES : includes
    LANGUAGE_SCOPES ||--|{ LANGUAGES : includes
    LANGUAGE_SCRIPTS ||--|{ LANGUAGES : includes
    LANGUAGE_TYPES ||--|{ LANGUAGES : includes
    LANGUAGES ||--|{ LOCALES : includes
```

<h2>Language Families</h2>
<p><strong>Data Dictionary</strong></p>
<table>
    <thead>
        <tr>
            <th>#</th>
            <th>Name</th>
            <th title="Data type">Type</th>
            <th>Length</th>
            <th title="Nullable">Null</th>
            <th title="Auto increment">AI++</th>
            <th title="Primary key">PK</th>
            <th title="Foreign key">FK</th>
            <th title="Unique key">UK</th>
            <th title="Index key">IK</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>1</td>
            <td>id</td>
            <td>integer</td>
            <td>5</td>
            <td>❌</td>
            <td>✅</td>
            <td>✅</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
        </tr>
        <tr>
            <td>2</td>
            <td>parent_id</td>
            <td>integer</td>
            <td>5</td>
            <td>✅</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
        </tr>
        <tr>
            <td>3</td>
            <td>iso_639_5</td>
            <td>string</td>
            <td>3</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td>✅</td>
            <td>❌</td>
        </tr>
        <tr>
            <td>4</td>
            <td>name</td>
            <td>string</td>
            <td>255</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
        </tr>
    </tbody>
</table>
<p><strong>Format Available</strong></p>
<p>Click one of the buttons below to view "language families" data:</p>
<p>
    <a target="_blank" title="Json format of language families" href="https://github.com/dyonmulya/data-catalogs/blob/main/assets/data/json/lang_families.json"><img alt="Json format of language families" src="https://img.shields.io/badge/language%20families-118%20records-000000?logo=json"/></a>
    <a target="_blank" title="PHP format of language families" href="https://github.com/dyonmulya/data-catalogs/blob/main/assets/data/php/lang_families.php"><img alt="PHP format of language families" src="https://img.shields.io/badge/language%20families-118%20records-787CB5?logo=php"/></a>
    <a target="_blank" title="XML format of language families" href="https://github.com/dyonmulya/data-catalogs/blob/main/assets/data/xml/lang_families.xml"><img alt="XML format of language families" src="https://img.shields.io/badge/language%20families-118%20records-f1662a?logo=xml"/></a>
</p>

<h2>Language Scopes</h2>
<p><strong>Data Dictionary</strong></p>
<table>
    <thead>
        <tr>
            <th>#</th>
            <th>Name</th>
            <th title="Data type">Type</th>
            <th>Length</th>
            <th title="Nullable">Null</th>
            <th title="Auto increment">AI++</th>
            <th title="Primary key">PK</th>
            <th title="Foreign key">FK</th>
            <th title="Unique key">UK</th>
            <th title="Index key">IK</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>1</td>
            <td>id</td>
            <td>integer</td>
            <td>5</td>
            <td>❌</td>
            <td>✅</td>
            <td>✅</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
        </tr>
        <tr>
            <td>2</td>
            <td>name</td>
            <td>string</td>
            <td>255</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
        </tr>
        <tr>
            <td>3</td>
            <td>description</td>
            <td>string</td>
            <td></td>
            <td>✅</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
        </tr>
    </tbody>
</table>
<p><strong>Format Available</strong></p>
<p>Click one of the buttons below to view "language scopes" data:</p>
<p>
    <a target="_blank" title="Json format of language scopes" href="https://github.com/dyonmulya/data-catalogs/blob/main/assets/data/json/lang_scopes.json"><img alt="Json format of language scopes" src="https://img.shields.io/badge/language%20scopes-3%20records-000000?logo=json"/></a>
    <a target="_blank" title="PHP format of language scopes" href="https://github.com/dyonmulya/data-catalogs/blob/main/assets/data/php/lang_scopes.php"><img alt="PHP format of language scopes" src="https://img.shields.io/badge/language%20scopes-3%20records-787CB5?logo=php"/></a>
    <a target="_blank" title="XML format of language scopes" href="https://github.com/dyonmulya/data-catalogs/blob/main/assets/data/xml/lang_scopes.xml"><img alt="XML format of language scopes" src="https://img.shields.io/badge/language%20scopes-3%20records-f1662a?logo=xml"/></a>
</p>

<h2>Language Scripts</h2>
<p><strong>Data Dictionary</strong></p>
<table>
    <thead>
        <tr>
            <th>#</th>
            <th>Name</th>
            <th title="Data type">Type</th>
            <th>Length</th>
            <th title="Nullable">Null</th>
            <th title="Auto increment">AI++</th>
            <th title="Primary key">PK</th>
            <th title="Foreign key">FK</th>
            <th title="Unique key">UK</th>
            <th title="Index key">IK</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>1</td>
            <td>id</td>
            <td>integer</td>
            <td>5</td>
            <td>❌</td>
            <td>✅</td>
            <td>✅</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
        </tr>
        <tr>
            <td>2</td>
            <td>iso_15924_code</td>
            <td>string</td>
            <td>4</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td>✅</td>
            <td>❌</td>
        </tr>
        <tr>
            <td>3</td>
            <td>iso_15924_numeric</td>
            <td>string</td>
            <td>3</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td>✅</td>
            <td>❌</td>
        </tr>
        <tr>
            <td>4</td>
            <td>name</td>
            <td>string</td>
            <td>255</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
        </tr>
        <tr>
            <td>5</td>
            <td>direction</td>
            <td>string</td>
            <td>3</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
        </tr>
    </tbody>
</table>
<p><strong>Format Available</strong></p>
<p>Click one of the buttons below to view "language scripts" data:</p>
<p>
    <a target="_blank" title="Json format of language scripts" href="https://github.com/dyonmulya/data-catalogs/blob/main/assets/data/json/lang_scripts.json"><img alt="Json format of language scripts" src="https://img.shields.io/badge/language%20scripts-29%20records-000000?logo=json"/></a>
    <a target="_blank" title="PHP format of language scripts" href="https://github.com/dyonmulya/data-catalogs/blob/main/assets/data/php/lang_scripts.php"><img alt="PHP format of language scripts" src="https://img.shields.io/badge/language%20scripts-29%20records-787CB5?logo=php"/></a>
    <a target="_blank" title="XML format of language scripts" href="https://github.com/dyonmulya/data-catalogs/blob/main/assets/data/xml/lang_scripts.xml"><img alt="XML format of language scripts" src="https://img.shields.io/badge/language%20scripts-29%20records-f1662a?logo=xml"/></a>
</p>

<h2>Language Types</h2>
<p><strong>Data Dictionary</strong></p>
<table>
    <thead>
        <tr>
            <th>#</th>
            <th>Name</th>
            <th title="Data type">Type</th>
            <th>Length</th>
            <th title="Nullable">Null</th>
            <th title="Auto increment">AI++</th>
            <th title="Primary key">PK</th>
            <th title="Foreign key">FK</th>
            <th title="Unique key">UK</th>
            <th title="Index key">IK</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>1</td>
            <td>id</td>
            <td>integer</td>
            <td>5</td>
            <td>❌</td>
            <td>✅</td>
            <td>✅</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
        </tr>
        <tr>
            <td>2</td>
            <td>name</td>
            <td>string</td>
            <td>255</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
        </tr>
        <tr>
            <td>3</td>
            <td>description</td>
            <td>string</td>
            <td></td>
            <td>✅</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
        </tr>
    </tbody>
</table>
<p><strong>Format Available</strong></p>
<p>Click one of the buttons below to view "language types" data:</p>
<p>
    <a target="_blank" title="Json format of language types" href="https://github.com/dyonmulya/data-catalogs/blob/main/assets/data/json/lang_types.json"><img alt="Json format of language types" src="https://img.shields.io/badge/language%20types-6%20records-000000?logo=json"/></a>
    <a target="_blank" title="PHP format of language types" href="https://github.com/dyonmulya/data-catalogs/blob/main/assets/data/php/lang_types.php"><img alt="PHP format of language types" src="https://img.shields.io/badge/language%20types-6%20records-787CB5?logo=php"/></a>
    <a target="_blank" title="XML format of language types" href="https://github.com/dyonmulya/data-catalogs/blob/main/assets/data/xml/lang_types.xml"><img alt="XML format of language types" src="https://img.shields.io/badge/language%20types-6%20records-f1662a?logo=xml"/></a>
</p>

<h2>Languages</h2>
<p><strong>Data Dictionary</strong></p>
<table>
    <thead>
        <tr>
            <th>#</th>
            <th>Name</th>
            <th title="Data type">Type</th>
            <th>Length</th>
            <th title="Nullable">Null</th>
            <th title="Auto increment">AI++</th>
            <th title="Primary key">PK</th>
            <th title="Foreign key">FK</th>
            <th title="Unique key">UK</th>
            <th title="Index key">IK</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>1</td>
            <td>id</td>
            <td>integer</td>
            <td>10</td>
            <td>❌</td>
            <td>✅</td>
            <td>✅</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
        </tr>
        <tr>
            <td>2</td>
            <td>iso_639_1</td>
            <td>string</td>
            <td>2</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td>✅</td>
            <td>❌</td>
        </tr>
        <tr>
            <td>3</td>
            <td>iso_639_2</td>
            <td>string</td>
            <td>3</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td>✅</td>
            <td>❌</td>
        </tr>
        <tr>
            <td>4</td>
            <td>iso_639_3</td>
            <td>string</td>
            <td>3</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td>✅</td>
            <td>❌</td>
        </tr>
        <tr>
            <td>5</td>
            <td>aname</td>
            <td>string</td>
            <td>255</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
        </tr>
        <tr>
            <td>6</td>
            <td>uname</td>
            <td>string</td>
            <td>255</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
        </tr>
        <tr>
            <td>7</td>
            <td>family_id</td>
            <td>integer</td>
            <td>5</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td title="related to the `id` field in `language families` on UPDATE = CASCADE and on DELETE = CASCADE">✅</td>
            <td>❌</td>
            <td>❌</td>
        </tr>
        <tr>
            <td>8</td>
            <td>scope_id</td>
            <td>integer</td>
            <td>5</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td title="related to the `id` field in `language scopes` on UPDATE = CASCADE and on DELETE = CASCADE">✅</td>
            <td>❌</td>
            <td>❌</td>
        </tr>
        <tr>
            <td>9</td>
            <td>script_id</td>
            <td>integer</td>
            <td>5</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td title="related to the `id` field in `language scripts` on UPDATE = CASCADE and on DELETE = CASCADE">✅</td>
            <td>❌</td>
            <td>❌</td>
        </tr>
        <tr>
            <td>10</td>
            <td>type_id</td>
            <td>integer</td>
            <td>5</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td title="related to the `id` field in `language types` on UPDATE = CASCADE and on DELETE = CASCADE">✅</td>
            <td>❌</td>
            <td>❌</td>
        </tr>
        <tr>
            <td>11</td>
            <td>flag</td>
            <td>string</td>
            <td>2083</td>
            <td>✅</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
        </tr>
    </tbody>
</table>
<p><strong>Format Available</strong></p>
<p>Click one of the buttons below to view "languages" data:</p>
<p>
    <a target="_blank" title="Json format of languages" href="https://github.com/dyonmulya/data-catalogs/blob/main/assets/data/json/languages.json"><img alt="Json format of languages" src="https://img.shields.io/badge/languages-183%20records-000000?logo=json"/></a>
    <a target="_blank" title="PHP format of languages" href="https://github.com/dyonmulya/data-catalogs/blob/main/assets/data/php/languages.php"><img alt="PHP format of languages" src="https://img.shields.io/badge/languages-183%20records-787CB5?logo=php"/></a>
    <a target="_blank" title="XML format of languages" href="https://github.com/dyonmulya/data-catalogs/blob/main/assets/data/xml/languages.xml"><img alt="XML format of languages" src="https://img.shields.io/badge/languages-183%20records-f1662a?logo=xml"/></a>
</p>

<h2>Locales</h2>
<p><strong>Data Dictionary</strong></p>
<table>
    <thead>
        <tr>
            <th>#</th>
            <th>Name</th>
            <th title="Data type">Type</th>
            <th>Length</th>
            <th title="Nullable">Null</th>
            <th title="Auto increment">AI++</th>
            <th title="Primary key">PK</th>
            <th title="Foreign key">FK</th>
            <th title="Unique key">UK</th>
            <th title="Index key">IK</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>1</td>
            <td>id</td>
            <td>integer</td>
            <td>15</td>
            <td>❌</td>
            <td>✅</td>
            <td>✅</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
        </tr>
        <tr>
            <td>2</td>
            <td>code</td>
            <td>string</td>
            <td>50</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td>✅</td>
            <td>❌</td>
        </tr>
        <tr>
            <td>3</td>
            <td>aname</td>
            <td>string</td>
            <td>255</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
        </tr>
        <tr>
            <td>4</td>
            <td>uname</td>
            <td>string</td>
            <td>255</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
        </tr>
        <tr>
            <td>5</td>
            <td>language_id</td>
            <td>integer</td>
            <td>10</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td title="related to the `id` field in `languages` on UPDATE = CASCADE and on DELETE = CASCADE">✅</td>
            <td>❌</td>
            <td>❌</td>
        </tr>
        <tr>
            <td>6</td>
            <td>flag</td>
            <td>string</td>
            <td>2083</td>
            <td>✅</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
        </tr>
    </tbody>
</table>
<p><strong>Format Available</strong></p>
<p>Click one of the buttons below to view "locales" data:</p>
<p>
    <a target="_blank" title="Json format of locales" href="https://github.com/dyonmulya/data-catalogs/blob/main/assets/data/json/locales.json"><img alt="Json format of locales" src="https://img.shields.io/badge/locales-413%20records-000000?logo=json"/></a>
    <a target="_blank" title="PHP format of locales" href="https://github.com/dyonmulya/data-catalogs/blob/main/assets/data/php/locales.php"><img alt="PHP format of locales" src="https://img.shields.io/badge/locales-413%20records-787CB5?logo=php"/></a>
    <a target="_blank" title="XML format of locales" href="https://github.com/dyonmulya/data-catalogs/blob/main/assets/data/xml/locales.xml"><img alt="XML format of locales" src="https://img.shields.io/badge/locales-413%20records-f1662a?logo=xml"/></a>
</p>