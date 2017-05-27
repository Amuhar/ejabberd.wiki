# XEP-0198 for s2s
## client part
0. **mod_stream_mgmt_s2s.erl**.
1. Configuring stream management:
   * Add hook for **s2s_out_init** event in **mod_stream_mgmt_s2s.erl**;
   * Add **ejabberd_s2s_out:handle_stream_start/2** function;
   * Run event **s2s_out_stream_start** in **ejabberd_s2s_out:handle_stream_start/2** function;
   * Add hook for **s2s_out_stream_start** event in **mod_stream_mgmt_s2s.erl**.
2. Check urn:xmpp:sm:3 support in remote server:
   * Add **ejabberd_s2s_out:handle_unauthenticated_features/2** function;
   * Add **ejabberd_s2s_out:handle_authenticated_features/2** function;
   * Run **s2s_out_unauthenticated_features** and **s2s_out_authenticated_features** events;
   * Add hooks for **s2s_out_unauthenticated_features** and **s2s_out_authenticated_features** events in **mod_stream_mgmt_s2s.erl**;
   * Check **urn:xmpp:sm:3** support and maybe change stream management state.
3. Enable stream management (with resume = true and max resumption time ?):
   * Run event **s2s_out_stream_established** in **ejabberd_s2s_out:handle_stream_established/1** function;
   * Send **enable** message to remote server using **ejabberd_s2s_out:send/2** function;
4. Receive **enabled** message from remote server:
   * Add hook for **s2s_out_packet** event in **mod_stream_mgmt_s2s.erl**;
5. Request acknowledgement after every sent stanza:
   * Add hook for **s2s_out_handle_send** event in **mod_stream_mgmt_s2s.erl**;
   * Request an acknowledgement if stanza was sent successfully.
6. Receive acknowledgement:
   * Using hook for **s2s_out_packet** event.
7. Stream is terminated (event **s2s_out_closed**).
   * Add hook for **s2s_out_closed** event in **mod_stream_mgmt_s2s.erl**;
   * Reconnect to remote server;
   * Request resumption;
   * Retransmit any stanzas that were not handled during the previous session;
   * Alternative action regarding any unhandled stanzas.
8. Add event s2s_out_terminated and hook for it (?).