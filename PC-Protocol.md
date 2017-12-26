# PacketCluster's PCxx protocol
_Source_: CLX Documentation at [http://www.febo.com/packet/clx/clx-7.html](http://www.febo.com/packet/clx/clx-7.html)
## PC Protocol description
<pre>
PC10    Talk mode
PC11    DX info
PC12    Announcement
PC13    Stn into CONF
PC14    Stn out of CONF
PC15    Conference mode
PC16    PC stn add
PC17    PC stn delete
PC18    Initialisation: RequestInit
PC19    Initialisation: NodeAdd
PC20    Initialisation: InitDone
PC21    Initialisation: NodeDelete
PC22    Initialisation: PCDone
PC23    WWV Info
PC24    Here status info
PC25    DX/WWV merge request
PC26    DX merge info
PC27    WWV merge info
PC28    mail: SendSubject
PC29    mail: SendText
PC30    mail: AckSubject
PC31    mail: AckText
PC32    mail: CompleteText
PC33    mail: AckCompleteText
PC34    Remote commands: Command *
PC35    Remote commands: Response *
PC36    Remote commands: Show command
PC37    Needs database update
PC38    Connected node list
PC39    NodeDelete w/disc
PC40    PC file forward
PC41    User info
PC42    Forwarding abort
PC43    PC-mail: External mail, Send subject
PC44    Remote DB request
PC45    Remote DB response
PC46    Remote DB complete
PC47    Remote DB update
PC48    Remote user DB update
PC49    Bulletin mail delete
PC50    Local user count
PC51    Ping request or answer

*) PC34 and PC35 are PC84 and PC85 for CLX-to-CLX remote commands.
</pre>

## Syntax description

    PC10^from-stn^to-stn^msg^bell-flag^to-stn^from-pc^~
    PC11^DXfreq^DXcall^DXmisc^Date^Time^logger^from-pc^hops^~
    PC12^from-stn^to-PC^msg^sysop-flg^from-pc^wx-flg^hops^~
    PC13^stn^hops^
    PC14^stn^hops^
    PC15^from-stn^msg^hops^
    PC16^host^stn conf-mode here^stn conf-mode here^stn conf-mode here^...^...^hops^
    PC17^stn^from-pc^hops^
    PC18^cluster-info^ver^~
    PC19^here^PC-stn^talk^version^hops^
    PC20^
    PC21^PC-stn^reason^hops^
    PC22^
    PC23^date^hour^SFI^A^K^forecast^logger^from-pc^hops^~
    PC24^stn^here^hops^
    PC25^merge-stn^from-stn^DX-cnt^WWV-cnt^
    PC26^DXFreq^DXCall^date^time^info^logger^to-stn^~
    PC27^date^hour^SFI^A^K^forecast^logger^to-stn^~
    PC28^to-pc^from-pc^to-stn^from-stn^date^time^private-flag^subject^~
    PC29^to-pc^from-pc^msg-#^text^~
    PC30^to-pc^from-pc^msg-#^
    PC31^to-pc^from-pc^msg-#^
    PC32^to-pc^from-pc^msg-#^
    PC33^to-pc^from-pc^msg-#^
    PC34^to-pc^from-pc^cmd^~
    PC35^to-pc^from-pc^cmd-resp^~
    PC36^to-pc^from-pc^cmd^~
    PC37^to-pc^from-pc^stream^command^~
    PC38^node,node,node,...^~
    PC39^stn^reason^
    PC40^to-pc^from-pc^filename^bull-flag^line-cnt^
    PC41^stn^type^info^hops^~
    PC42^to-pc^from-pc^msg-#^
    PC43^to-pc^from-pc^to-stn^date^time^private-flg^subject^line-cnt^~
    PC44^to-pc^from-pc^stream^qualifier^key^user^
    PC45^to-pc^from-pc^stream^info^~
    PC46^to-pc^from-pc^stream^
    PC47^to-pc^from-pc^user^qualifier^key^stream^type^
    PC48^to-pc^from-pc^stream^qualifier^key^user^
    PC49^stn^subject^hops^~
    PC50^from-pc^usercnt^hops^
    PC51^to-pc^from-pc^ping^

    Legend
    ======

    logger       station that reports the info
    bell-flag    1=bell, 0=no bell
    merge-stn    node that provides the info
    DXCall       DX station call
    msg          message text
    DXFreq       DX station frequency
    PC-stn       PacketCluster node
    DXmisc       DX misc text
    stn          Call of connected station
    from-stn     originating station
    conf-mode    *=conf, -= no conf
    here         1=here, 0=no here
    to-stn       destination station
    host         Packet Cluster node call
    ping         1=request, 0=answer


