##Hierarchy

The following type-hierarchy is propose, where italics indicate and abstract type.

- _iterable_
  - _countable_
    - _ordered_
      - _queue_
        - _deque_
          - _list_
            - linked_list
            - array_list
          - linked_deque
        - linked_queue
      - stack
      - _data_set_
        - _dynamic_set_
          - tree_set
            - tree_multiset
          - hash_set
            - hash_multiset
        - _abstract_map_
          - _map_
            - tree_map
            - hash_map
          - _multimap_
            - tree_multimap
            - hash_multimap
        - static_set

Once this initial set of data structures has been implemented, thought might be put into
implementing graph and tree types.