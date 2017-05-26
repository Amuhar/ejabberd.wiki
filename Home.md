# XEP-0198 for s2s
## client part
0. mod_stream_mgmt_s2s.erl
1. Configuring stream management:
   * Add hook for ejabberd_s2s_out_init event in mod_stream_mgmt_s2s.erl;
   * Add ejabberd_s2s_out:handle_stream_start/2 function;
   * Run event s2s_out_stream_start;
   * Add hook for s2s_out_stream_start event in mod_stream_mgmt_s2s.erl.
2. Check urn:xmpp:sm:3 support in remote server:
   * Add ejabberd_s2s_out:handle_unauthenticated_features/2 function;
   * Add ejabberd_s2s_out:handle_authenticated_features/2 function;
   * Run s2s_out_unauthenticated_features and s2s_out_authenticated_features events;
   * Add hooks for s2s_out_unauthenticated_features and s2s_out_authenticated_features events;
   * Check urn:xmpp:sm:3 support and maybe change stream management state.
3. Enable stream management:
   * 