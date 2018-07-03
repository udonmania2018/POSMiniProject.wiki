> // JScrollPane
>
> JScrollPane scrollPane = new JScrollPane(table);
>
> scrollPane.setViewportBorder(new EmptyBorder(0, 0, 0, 0));
>
> scrollPane.setHorizontalScrollBarPolicy(ScrollPaneConstants.HORIZONTAL_SCROLLBAR_NEVER);
>
> scrollPane.setVerticalScrollBarPolicy(ScrollPaneConstants.VERTICAL_SCROLLBAR_NEVER);
>
> scrollPane.setBounds(29, 119, 750, 260);
>
> add(scrollPane, BorderLayout.CENTER);