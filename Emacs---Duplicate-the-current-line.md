```lisp
(defun duplicate-line (number)
  "Duplicate the current line."
  (interactive "p")
  (let ((p (point))
        (b (line-beginning-position 1))
        (e (line-end-position 1))
        (c (or number 1)))
    (atomic-change-group
      (while (> c 0)
        (goto-char e)
        (open-line 1)
        (next-line 1)
        (insert (buffer-substring b e))
        (setq c (1- c)))
      (move-beginning-of-line 1)
      (forward-char (- p b)))))
```

Sublime Text's key binding:

```lisp
(global-set-key (kbd "C-S-d") 'duplicate-line)
```
