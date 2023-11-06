<b>Minidlna - Webinterface</b> <i>(rev15a)</i>

<u>is a basic Webinterface for <b>minidlna-Servers</b></u>
MiniDLNA-Project: <https://sourceforge.net/projects/minidlna/> (now named ReadyMedia)

<u>To configure the Webinterface just edit the file:</u>
<i>/inc/config.inc.php</i>
--beginn--
$path_to_db = "{absolute path to your minidlna-files.db}"
$debug_sqls = true or false (without ") .. if you want to show the SQL-Queries done in background
$fdownload = true or false (without ") .. if you want to enable download of single-files
$jdownload = true or false (without ") .. if you want to enable the DLC/CCF/RSDF-Generator for bulk-download
--end--

<u>The following is needed:</u>
1. Apache-Webserver (or similar)
2. PHP5
3. PHP-SQLITE3 (not PHP-SQLITE!) because minidlna-db is in Sqlite3-Format
4. Javascript enabled Website
