# `./get-ds-info`

Transform a domain name into an LDAP DN or a Directory Server instance ID.
If DOMAIN is omitted, the current local domain is used.

Scope of Applicability:

* Domain DN generation (-d) formats the input to RFC 2247 layout.
  Compatible with FreeIPA, ALD Pro, Active Directory, and OpenLDAP.
* Instance ID generation (-i) generates uppercase hyphen-separated identifiers.
  Matches 389 Directory Server instance names in FreeIPA/ALD Pro environments.
* Without a DOMAIN argument, the script relies on a correctly
  configured system local domain via `hostname -d`.

Limitations:

* The script acts as a fast translation tool and does not validate DNS.
  compliance Invalid input characters are passed directly to `sed` and `tr`.
* Suffix generation assumes the LDAP directory tree is strictly mapped to the
  DNS structure. Custom directory roots (e.g., `o=company`) are out of scope.
* The instance name format (-i) is inherently tailored to Red Hat, FreeIPA,
  and ALD Pro conventions, where instances are named after the Kerberos Realm.

Requirements:

* POSIX-compliant shell
* hostname
* sed
* tr

# `./ldap-employee-number`

Print an employee number using ldap default settings.


    Usage: ldap-employee-number [-s] [-v[v]] [uid]
    Print an employee number using ldap default settings.
    See ldap.conf(5) for details.
    


Requirements

* ldapsearch
* base64
* awk (optionally)

# `./ldif-decode`

Unwrap and decode LDIF data streams


    Unwrap and decode LDIF data streams
    
    Usage:
    	... | ldif-decode [OPTIONS] [LDAP-ATTR-PATTERNS...]
    
    Options:
    	-b	Decode base64-encoded values
    	-j	Pretty-print JSON data
    
    Example:
    	# Decode and extract specific attributes from LDIF files
    	cat *.ldif | ldif-decode -bj dn mail 'krb*'
    


Requirements

- bash 4.4+
- awk
- base64
- jq
- sed
- hexdump

