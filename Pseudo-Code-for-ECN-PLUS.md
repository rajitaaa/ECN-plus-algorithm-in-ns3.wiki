 ECN capability is negotiated during the three-way TCP handshake
	
	 
	

	
    1) Sender sends SYN + CWR + ECE
	
         if (ecn_capable)
	
	        {
	
	        SendEmptyPacket (TcpHeader::SYN | TcpHeader::ECE=1| TcpHeader::CWR=1 | IpHeader::ECT=0 | IpHeader::CE=0);
	
            }
	
	     else
	
	       {
	
	         SendEmptyPacket (TcpHeader::SYN);
	
	       }
	
	      m_ecnState = ECN_DISABLED;
	

	
	  2) Receiver sends SYN + ACK + ECE
	
	  
        if (ecn_capable)
	
	   {
	
	     SendEmptyPacket (TcpHeader::SYN | TcpHeader::ACK |TcpHeader::ECE=1 | TcpHeader::CWR=0 | IpHeader::ECT=0 | IpHeader::CE=1);
	
          m_ecnState = ECN_IDLE;
	
	    }
	
	    else
	
	   {
	
	      SendEmptyPacket (TcpHeader::SYN | TcpHeader::ACK);
	
          m_ecnState = ECN_DISABLED;
	
	    }
	
	  	
	3) Sender sends ACK
	
	
	    if (ecn_capable)
	
	    {
	
         if(HTTPMethod=GET)
         {
            SendPacket (TcpHeader::ACK | TcpHeader::ECE | TcpHeader::CWR | IpHeader::ECT=0 | IpHeader::CE=1);
         }
         
         else
         {
            SendPacket (Data | TcpHeader::ACK | TcpHeader::ECE | TcpHeader::CWR |IpHeader::ECT=0 | IpHeader::CE=1);
         }
        
         m_ecnState = ECN_IDLE;
	
	    }
	
	  else
	   {
	      m_ecnState = ECN_DISABLED;
	   }
	
	  