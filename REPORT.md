# Metasploitable 2 – Network Security Assessment Report

## 1. Executive Summary

A network security assessment was conducted against Metasploitable 2 in an isolated Oracle VirtualBox Host-only network.

The assessment covered network discovery and service enumeration, FTP, SMB, HTTP, and WebDAV. The testing identified several security weaknesses and configuration concerns, including anonymous FTP authentication, anonymous SMB access with verified file upload to the `tmp` share, legacy web-server software disclosure, publicly displayed default credentials, and unauthenticated WebDAV metadata access.

All observations in this report are based on the saved command outputs in the `evidence/` directory. Risk ratings are preliminary and reflect the behavior observed in this educational lab; they are not a measurement of impact in a production environment.

## 2. Scope and Environment
 
|   Component     |                            Details                                   |
|     ---         |                             ---                                      |
| Target          | Metasploitable 2                                                     |
| Target IP       | `192.168.56.101`                                                     |
| Attacker system | Kali Linux                                                           |
| Network         | Oracle VirtualBox Host-only                                          |
| Assessment type | Educational network security assessment                              |
| Scope           | The Metasploitable 2 virtual machine and the services exposed by it  |

Only the lab target identified above was assessed.

## 3. Tools Used

- Nmap
- cURL
- SMBClient
- FTP client
- Oracle VirtualBox

## 4. Findings

### Finding 01 – Anonymous FTP Access

**Preliminary severity:** Medium

**Evidence:** The FTP service accepted an anonymous login (FTP response code `230`). The FTP root listing returned no visible files during the manual check. See `evidence/02-ftp.txt`.

**Risk:** Anonymous authentication may allow unauthorised users to access files that the FTP service makes available. The FTP service also reported that its control and data connections use plaintext, so information transmitted over FTP may be exposed to someone able to monitor the network.

**Validation and limitation:** Anonymous login was confirmed, but the directory listing was empty. FTP upload/write permissions were not tested. This assessment therefore does not claim that files could be uploaded or modified through FTP.

**Recommendation:** Disable anonymous FTP unless there is a documented business requirement. If file transfer is required, use SFTP or appropriately configured FTPS, enforce authentication, and restrict access to the minimum required directories.

### Finding 02 – Anonymous SMB Access and Write Access to `tmp`

**Preliminary severity:** High

**Evidence:** Anonymous access to the SMB `tmp` share was successful. A directory listing was obtained and a test file upload succeeded. See `evidence/03-smb.txt`.

**Risk:** Unauthenticated users may be able to place files in a network share or access information stored there. Uncontrolled write access can create opportunities for unauthorised file placement and may affect the integrity of data in the share.

**Validation and limitation:** Anonymous access and upload to the `tmp` share were verified. This does not, by itself, demonstrate that an uploaded file can be executed or that the host was compromised.

**Recommendation:** Disable guest/anonymous access where it is not required. Restrict share permissions, remove unnecessary write access, and apply least-privilege access controls. Review share contents and monitor access.

### Finding 03 – Legacy Web Server and PHP Version Disclosure

**Preliminary severity:** Medium (requires vulnerability validation)

**Evidence:** HTTP response headers disclosed Apache `2.2.8` on Ubuntu and PHP `5.2.4`. See `evidence/04-http.txt`.

**Risk:** These are legacy software versions and may lack current security fixes. Version disclosure also gives an observer information that could help guide further assessment.

**Validation and limitation:** The versions were identified from server response headers. Specific CVE applicability and exploitability were not confirmed by this assessment.

**Recommendation:** Replace unsupported software with currently supported versions, apply security updates, and reduce unnecessary version disclosure in server headers where practical.

### Finding 04 – Default Credentials Displayed on the Homepage

**Preliminary severity:** Medium; potentially High if the credentials are still valid

**Evidence:** The Metasploitable 2 homepage displayed the credentials `msfadmin/msfadmin`. See `evidence/04-http.txt`.

**Risk:** Publicly displayed credentials may enable unauthorised access if they remain valid and are accepted by an accessible service.

**Validation and limitation:** The credentials were observed on the homepage. Successful authentication using these credentials was not tested as part of this finding, so their current validity is not confirmed.

**Recommendation:** Remove credentials from public pages and documentation. Change default credentials before deployment, use unique strong passwords, and ensure credentials are not reused across services.

### Finding 05 – WebDAV Metadata Accessible Without Authentication

**Preliminary severity:** Low to Medium

**Evidence:** An unauthenticated WebDAV `PROPFIND` request to `/dav/` returned HTTP `207 Multi-Status` and metadata identifying `/dav/` as a collection. See `evidence/06-webdav-propfind.txt`.

**Risk:** Unauthenticated users may be able to learn information about WebDAV resources, such as resource names, types, or metadata. The amount of information exposed depends on the server configuration and directory contents.

**Validation and limitation:** Unauthenticated metadata access was confirmed. The server's `OPTIONS` response advertised methods including `DELETE`, `TRACE`, `PROPFIND`, `PROPPATCH`, `COPY`, `MOVE`, `LOCK`, and `UNLOCK`. See `evidence/05-webdav-options.txt`. An advertised method does not prove that the method can successfully change or delete resources. WebDAV upload and deletion permissions were not tested.

**Recommendation:** Disable WebDAV if it is not required. If it is required, restrict access to authorised users, limit enabled methods to those needed, and enforce appropriate permissions and monitoring.

## 5. Risk Summary

The following ratings are preliminary, based on the observed lab behavior. They should be reassessed in a real environment using business context, exposure, likelihood, and impact.

|           Finding                      |       Preliminary severity        |                            Main reason                                     |
|             ---                        |              ---                  |                                ---                                         |
| Anonymous FTP access                   | Medium                            | Unauthenticated login; accessible file exposure depends on configuration   |
| Anonymous SMB access and `tmp` upload  | High                              | Anonymous write access was verified                                        |
| Legacy Apache/PHP versions             | Medium                            | Unsupported/legacy versions disclosed; exploitability not validated        |
| Default credentials displayed          | Medium; potentially High if valid | Credentials were publicly displayed, but authentication was not tested     |
| Unauthenticated WebDAV metadata access | Low–Medium                        | Resource metadata was accessible; write/delete capability was not verified |

## 6. Assessment Limitations

- Service versions were identified through banners and HTTP response headers; version strings alone do not prove that a specific vulnerability is exploitable.
- CVE applicability and exploitability were not confirmed.
- FTP anonymous authentication was confirmed, but the FTP root listing showed no visible files and FTP write permissions were not tested.
- Anonymous SMB access and a test file upload to the `tmp` share were verified. File execution or host compromise was not tested.
- Default credentials were observed on the homepage; successful authentication using those credentials was not verified.
- WebDAV `PROPFIND` metadata access was verified. The `OPTIONS` response showed advertised methods, but WebDAV upload and deletion permissions were not tested.
- Findings are limited to the isolated VirtualBox Host-only lab environment and should not be treated as proof of exposure on any production system.

## 7. Conclusion

The assessment provided practical experience in network reconnaissance, service enumeration, access-control testing, evidence collection, and security reporting.

The most significant verified issue in this lab was anonymous SMB write access to the `tmp` share. Other observations included anonymous FTP authentication, legacy software version disclosure, publicly displayed default credentials, and unauthenticated WebDAV metadata access.

The findings demonstrate the importance of secure service configuration, least-privilege access control, supported software versions, and evidence-based risk reporting.

## 8. Disclaimer

This assessment was conducted for educational purposes in an isolated Oracle VirtualBox Host-only lab using Metasploitable 2, an intentionally vulnerable virtual machine.

No production systems were tested. Do not expose Metasploitable 2 to an untrusted network.
