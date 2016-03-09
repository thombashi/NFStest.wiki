Usage: nfstest_pnfs --server <server> [options]

Basic pNFS functional tests
===========================
Verify basic pNFS functionality for file (both READ and WRITE), including
opening a second file within the same mount and having a lock on the file.
Also, verify basic pNFS functionality for a file opened for both READ and
WRITE while reading the file first and then writing to it or the other way
around by writing to the file fist and then reading the file. These tests
verify proper functionality of pNFS and NFSv4.1 as well.

Examples:
    The only required option is --server
    $ nfstest_pnfs --server 192.168.0.11

Notes:
    The user id in the local host must have access to run commands as root
    using the 'sudo' command without the need for a password.

Available tests:
    read:
        Verify basic pNFS functionality on a couple of files opened for
        reading within the same mount.

    write:
        Verify basic pNFS functionality on a couple of files opened for
        writing and then re-opening the first file for writing within
        the same mount.

    write_read:
        Verify basic pNFS functionality on a couple of files opened for
        writing and then re-opening the first file for reading within
        the same mount.

    read_lock:
        Verify traffic for locked file opened for reading using pNFS.

    write_lock:
        Verify traffic for locked file opened for writing using pNFS.

    setattr:
        Verify setattr traffic for file using pNFS.

    setattr_lock:
        Verify setattr traffic for locked file using pNFS.

    rw_read:
        Verify traffic for file opened for read and write: reading file first.

    rw_write:
        Verify traffic for file opened for read and write: writing file first.

    one_ds:
        Verify client only connects to the DS with I/O.

    rsize:
        Verify traffic for file using pNFS when mount option rsize < 4096.

    wsize:
        Verify traffic for file using pNFS when mount option wsize < 4096.

    rwsize:
        Verify traffic for file using pNFS when mount option rsize < 4096 and wsize < 4096.

    nfsvers:
        Verify file created with pNFS is read correctly from different versions
        of NFS. Also, verify files created with different versions of NFS are
        read correctly from pNFS

Options:
  --version              show program's version number and exit
  -h, --help             show this help message and exit
  -f FILE, --file=FILE   File where options are specified besides the system
                         wide file /etc/nfstest, user wide file $HOME/.nfstest
                         or in the current directory .nfstest file

  NFS specific options:
    -s SERVER, --server=SERVER
                         Server name or IP address
    -e EXPORT, --export=EXPORT
                         Exported file system to mount [default: '/']
    --nfsversion=NFSVERSION
                         NFS version, e.g., 3, 4, 4.1, etc. [default: 4.1]
    -m MTPOINT, --mtpoint=MTPOINT
                         Mount point [default: '/mnt/t']
    -p PORT, --port=PORT
                         NFS server port [default: 2049]
    --proto=PROTO        NFS protocol name [default: 'tcp']
    --sec=SEC            Security flavor [default: 'sys']
    -o MTOPTS, --mtopts=MTOPTS
                         Mount options [default: 'hard,rsize=4096,wsize=4096']
    --datadir=DATADIR    Data directory where files are created, directory is
                         created on the mount point [default: '']

  Logging options:
    -v VERBOSE, --verbose=VERBOSE
                         Verbose level for debug messages [default: 'none']
    --tverbose=TVERBOSE  Verbose level for test messages [default: '1']
    --createlog          Create log file
    --warnings           Display warnings
    --tag=TAG            Informational tag, it is displayed as an INFO message
                         [default: '']

  Packet trace options:
    --createtraces       Create a packet trace for each test
    --tbsize=TBSIZE      Capture buffer size for tcpdump [default: '50000']
    --trcdelay=TRCDELAY  Seconds to delay before stopping packet trace
                         [default: 0.0]
    --keeptraces         Do not remove any trace files [default: remove trace
                         files if no errors]
    --rmtraces           Remove trace files [default: remove trace files if no
                         errors]
    -i INTERFACE, --interface=INTERFACE
                         Device interface [default: automatically selected]

  File options:
    --nfiles=NFILES      Number of files to create [default: 2]
    --filesize=FILESIZE  File size to use for test files [default: 65536]
    --rsize=RSIZE        Read size to use when reading files [default: 4096]
    --wsize=WSIZE        Write size to use when writing files [default: 4096]
    --iodelay=IODELAY    Seconds to delay I/O operations [default: 0.1]
    --offset-delta=OFFSET_DELTA
                         Read/Write offset delta [default: 4096]

  Path options:
    --sudo=SUDO          Full path of binary for sudo [default:
                         '/usr/bin/sudo']
    --tcpdump=TCPDUMP    Full path of binary for tcpdump [default: 'tcpdump']
    --iptables=IPTABLES  Full path of binary for iptables [default:
                         '/sbin/iptables']
    --messages=MESSAGES  Full path of log messages file [default:
                         '/var/log/messages']
    --tmpdir=TMPDIR      Temporary directory [default: '/tmp']

  Debug options:
    --nocleanup          Do not cleanup created files
    --bugmsgs=BUGMSGS    File containing test messages to mark as bugs if they
                         failed
    --ignore             Ignore all bugs given by bugmsgs
    --nomount            Do not mount server and run the tests on local disk
                         space
    --basename=BASENAME  Base name for all files and logs [default:
                         automatically generated]
    --nfsdebug=NFSDEBUG  Set NFS kernel debug flags and save log messages
                         [default: '']
    --rpcdebug=RPCDEBUG  Set RPC kernel debug flags and save log messages
                         [default: '']

  Test options:
    --runtest=RUNTEST    Comma separated list of tests to run, if list starts
                         with a '^' then all tests are run except the ones
                         listed [default: 'all']
